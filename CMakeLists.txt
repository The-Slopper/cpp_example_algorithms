# Algorithms - (c) 2026 Example Org - MIT License
# Author: Engineering Team <engineering@example.com>
cmake_minimum_required(VERSION 3.27)
project(cpp_example_algorithms
        VERSION 1.0.0
        DESCRIPTION "Implementacao de referencia de algoritmos com complexidade documentada."
        HOMEPAGE_URL "https://git.example.com/cpp-example-algorithms"
        LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
include_directories(include)

file(GLOB SOURCES src/*.cpp)
add_executable(app ${SOURCES})

enable_testing()
add_test(NAME unit COMMAND app)
