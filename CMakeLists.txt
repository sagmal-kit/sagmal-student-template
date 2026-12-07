# The build of your SAGMAL repository. Build it with a preset of
# CMakePresets.json, for example:
#
#   cmake --preset host-release
#   cmake --build --preset host-release -j 4
#   build/host-release/runner --help

cmake_minimum_required(VERSION 3.24)
project(sagmal_student LANGUAGES CXX)

# The framework sets the build type Release only as the top project. Here
# the framework is a dependency, so this file sets the same default.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# C++20 without compiler extensions, as in the framework. These lines apply
# to the runner program with your code.
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# CMake gets the public framework at a fixed version. A new framework
# version changes only the tag GIT_TAG. Do not change the other lines.
include(FetchContent)
FetchContent_Declare(sagmal
  GIT_REPOSITORY https://github.com/sagmal-kit/sagmal-framework.git
  GIT_TAG v0.2.0
  GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(sagmal)

# The runner program with your kernels. The file of your graph algorithm
# comes into SOURCES later, with the framework version that adds the graph
# algorithms.
sagmal_add_runner(runner SOURCES src/kernels.cpp)
