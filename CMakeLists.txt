cmake_minimum_required(VERSION 3.16)
project(redis_lite LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Debug)
endif()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(redis-lite src/main.cpp)
target_compile_options(redis-lite PRIVATE -Wall -Wextra -Wpedantic)