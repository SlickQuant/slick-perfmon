find_package(GTest QUIET)

if(NOT GTest_FOUND)
    include(FetchContent)
    FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG v1.17.0
    )
    # For Windows: prevent overriding the parent project's compiler/linker settings
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)
endif()

if(MSVC)
    # C4324: structures padded by alignas. Deliberate here and in slick-queue -
    # the ring pointer and the sample record are both cache-line placed.
    add_compile_options(/wd4996 /wd4324)
endif()

function(slick_perfmon_add_test test_file)
    get_filename_component(test_name ${test_file} NAME_WE)
    add_executable(slick-perfmon-${test_name} ${test_file})
    target_include_directories(slick-perfmon-${test_name} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
    target_link_libraries(slick-perfmon-${test_name} PRIVATE slick::perfmon GTest::gtest_main)
    add_test(NAME slick-perfmon-${test_name} COMMAND slick-perfmon-${test_name})
endfunction()

# Backend and encoding logic. None of it depends on stamps actually being
# recorded, so it is worth running in every configuration - including the one
# with instrumentation compiled out, where these headers still have to compile
# and behave.
set(SLICK_PERFMON_LOGIC_TESTS
    test_event_id.cpp
    test_sample.cpp
    test_histogram.cpp
    test_accumulator.cpp
    test_open_map.cpp
    test_pairing.cpp
    test_seq.cpp
    test_thread_ring.cpp
)

foreach(test_file IN LISTS SLICK_PERFMON_LOGIC_TESTS)
    slick_perfmon_add_test(${test_file})
endforeach()

# Proves the disabled build costs nothing. Always built, and always with the
# switch forced off regardless of how the project was configured - that is the
# whole point of it.
add_executable(slick-perfmon-test_disabled test_disabled.cpp)
target_include_directories(slick-perfmon-test_disabled PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(slick-perfmon-test_disabled PRIVATE slick::perfmon GTest::gtest_main)
target_compile_definitions(slick-perfmon-test_disabled PRIVATE SLICK_PERFMON_ENABLED=0)
add_test(NAME slick-perfmon-test_disabled COMMAND slick-perfmon-test_disabled)

# The installed package, from the outside: a fresh configure of this source
# tree, installed with a non-default include directory, then a find_package()
# consumer built against it. A compiler is only handed on for a single-config
# generator; a Visual Studio one picks its own and warns at being told.
set(slick_perfmon_package_args
    -DSOURCE_DIR=${PROJECT_SOURCE_DIR}
    -DGENERATOR=${CMAKE_GENERATOR}
    -DPLATFORM=${CMAKE_GENERATOR_PLATFORM}
    -DTOOLSET=${CMAKE_GENERATOR_TOOLSET})
get_property(slick_perfmon_multi_config GLOBAL PROPERTY GENERATOR_IS_MULTI_CONFIG)
if(NOT slick_perfmon_multi_config)
    list(APPEND slick_perfmon_package_args -DCXX_COMPILER=${CMAKE_CXX_COMPILER})
endif()
# When enabled, it reuses this build's slick-queue and slick-shm, installed or
# fetched, so nothing is downloaded twice.
set(slick_perfmon_dep_args_all "")
if(SLICK_PERFMON_ENABLED)
    foreach(dep slick-queue slick-shm)
        string(TOUPPER ${dep} dep_upper)
        if(${dep}_SOURCE_DIR)
            list(APPEND slick_perfmon_dep_args_all
                 "-DFETCHCONTENT_SOURCE_DIR_${dep_upper}=${${dep}_SOURCE_DIR}")
        else()
            list(APPEND slick_perfmon_dep_args_all "-D${dep}_DIR=${${dep}_DIR}")
        endif()
    endforeach()
endif()

function(slick_perfmon_add_package_test name enabled)
    # A disabled package has no dependencies to point at.
    set(slick_perfmon_dep_args "")
    if(enabled)
        set(slick_perfmon_dep_args "${slick_perfmon_dep_args_all}")
    endif()
    add_test(NAME ${name}
             COMMAND ${CMAKE_COMMAND} ${slick_perfmon_package_args}
                     -DENABLED=${enabled}
                     -DWORK_DIR=${CMAKE_CURRENT_BINARY_DIR}/package_${enabled}
                     "-DDEP_ARGS=${slick_perfmon_dep_args}"
                     -P ${CMAKE_CURRENT_SOURCE_DIR}/package/check_install.cmake)
endfunction()

slick_perfmon_add_package_test(slick-perfmon-package OFF)
if(SLICK_PERFMON_ENABLED)
    slick_perfmon_add_package_test(slick-perfmon-package-enabled ON)
endif()

if(SLICK_PERFMON_ENABLED)
    # These assert that measurement works, which it cannot when every stamp has
    # been compiled out. Registering them in a disabled build would turn a
    # correctly-working configuration into a wall of red.
    set(SLICK_PERFMON_MEASURING_TESTS
        test_scoped.cpp
        test_collector.cpp
        test_thread_rings.cpp
        test_tsc.cpp
        test_output.cpp
        # Pure logic, but the shared name table is a shm segment, and a disabled
        # build deliberately does not depend on slick-shm at all - so this one
        # cannot be built there even though what it asserts still holds.
        test_names.cpp
    )

    foreach(test_file IN LISTS SLICK_PERFMON_MEASURING_TESTS)
        slick_perfmon_add_test(${test_file})
    endforeach()

    # Cross-process test: a real second process attaches the same segment. The
    # producer's path is baked in as a compile definition so the test never has
    # to guess where the build put it.
    add_executable(slick-perfmon-test-producer shm_producer/producer_main.cpp)
    target_link_libraries(slick-perfmon-test-producer PRIVATE slick::perfmon)

    slick_perfmon_add_test(test_shm.cpp)
    target_compile_definitions(slick-perfmon-test_shm PRIVATE
        PRODUCER_EXE_PATH="$<TARGET_FILE:slick-perfmon-test-producer>")
    add_dependencies(slick-perfmon-test_shm slick-perfmon-test-producer)

    # Work moved across a stamp by the compiler: checked in the asm listing.
    add_subdirectory(codegen)
else()
    message(STATUS
        "slick-perfmon: instrumentation disabled - skipping the measurement tests")
endif()
