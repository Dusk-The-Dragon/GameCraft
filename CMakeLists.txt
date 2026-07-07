cmake_minimum_required(VERSION 3.28)
project(GameCraft
    VERSION 1.0.0
    LANGUAGES C CXX
)
find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)
add_executable(3dEngine src/main.cpp deps/glad/glad.c)
target_link_libraries(3dEngine
    PRIVATE
        OpenGL::GL
        glfw
)