cmake_minimum_required(VERSION 3.20)
project(embedkit C CXX)
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 20)

# tests & examples only when embedkit is the top project, not when a firmware pulls it in
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
    set(_embedkit_top ON)
else()
    set(_embedkit_top OFF)
endif()

option(EMBEDKIT_BUILD_TESTS "Build the GoogleTest unit tests" ${_embedkit_top})
option(EMBEDKIT_BUILD_EXAMPLES "Build the PC demos, tty demo is posix only" ${_embedkit_top})

add_library(embedkit
    lib/bits.c
    lib/ringbuf.c
    lib/fsm.c
    lib/frame_parser.c
    lib/debounce.c
    transport/transport_mem.c
    transport/transport.c
)
add_library(embedkit::embedkit ALIAS embedkit)

if(UNIX)
  target_sources(embedkit PRIVATE transport/transport_tty.c)
endif()

target_include_directories(embedkit PUBLIC lib transport)
target_compile_options(embedkit PRIVATE -Wall -Wextra -Wconversion)

if(EMBEDKIT_BUILD_TESTS)
    # system gtest first, download only if there is none
    find_package(GTest QUIET)
    if(NOT GTest_FOUND)
        include(FetchContent)
        FetchContent_Declare(
          googletest
          URL https://github.com/google/googletest/archive/refs/tags/v1.15.2.zip
          DOWNLOAD_EXTRACT_TIMESTAMP true
        )
        FetchContent_MakeAvailable(googletest)
    endif()

    enable_testing()
    file(GLOB TESTS tests/*.cpp)
    add_executable(unit_tests ${TESTS})
    target_link_libraries(unit_tests embedkit GTest::gtest_main)
    include(GoogleTest)
    gtest_discover_tests(unit_tests)
endif()

if(EMBEDKIT_BUILD_EXAMPLES)
    add_executable(demo_loopback examples/demo_loopback.c)
    target_link_libraries(demo_loopback embedkit)

    if(UNIX)
        add_executable(demo_tty_listen examples/demo_tty_listen.c)
        target_link_libraries(demo_tty_listen embedkit)
    endif()
endif()
