cmake_minimum_required(VERSION 3.10)
project(MyProject)

add_library(GreeterLib STATIC "Greeter.h" "Greeter.cpp")
set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)
add_library(LeaverLib SHARED "Leaver.h" "Leaver.cpp")

add_executable(ConsoleExe "Client.cpp")

target_link_libraries(ConsoleExe GreeterLib LeaverLib)