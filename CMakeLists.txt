cmake_minimum_required(VERSION 3.16)
project(shooter_engine LANGUAGES CXX)

find_package(OpenGL REQUIRED)
find_package(glfw3 3.3 REQUIRED)

add_executable(shooter_engine main.cpp)
target_compile_features(shooter_engine PRIVATE cxx_std_17)
target_link_libraries(shooter_engine PRIVATE glfw OpenGL::GL)
