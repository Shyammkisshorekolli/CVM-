cmake_minimum_required(VERSION 3.16)
project(cvm++ CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(include)

add_executable(cvm
    src/main.cpp
    src/Lexer.cpp
    src/Parser.cpp
    src/Compiler.cpp
    src/VM.cpp
)

target_compile_options(cvm PRIVATE -Wall -Wextra -O2)
