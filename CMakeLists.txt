cmake_minimum_required(VERSION 3.23)#minium cmake version required
project(ClassicEngine)#namde of the project

add_executable(ClassicEngine)

add_library(GLAD STATIC Source/External/glad/glad.c)

target_include_directories(GLAD PUBLIC Headers/External/Glad)

target_link_libraries(ClassicEngine PRIVATE GLAD)

target_sources(
    ClassicEngine
    PRIVATE
        Source/Internal/main.cpp


)
target_compile_options(ClassicEngine PRIVATE
    $<$<CONFIG:Debug>:-g -O0>
)
