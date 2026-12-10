cmake_minimum_required(VERSION 3.21)
project(jalalaldin C)

set(CMAKE_C_STANDARD 23)
find_package(PkgConfig REQUIRED)
pkg_check_modules(GTK4 REQUIRED IMPORTED_TARGET gtk4)
add_executable(jalalaldin main.c)
target_link_libraries(jalalaldin PRIVATE PkgConfig::GTK4)
