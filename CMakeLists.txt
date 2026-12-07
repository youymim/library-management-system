# Minimal CMakeLists.txt for the library management system
cmake_minimum_required(VERSION 3.20)

project(LibrarySystem LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Tell MSVC that sources are UTF-8, so Chinese text is not garbled
if (MSVC)
    add_compile_options(/utf-8)
endif()

add_executable(library-system
    library-management-system.cpp
    Book.cpp
    BookManage.cpp
    User.cpp
    record.cpp
)
