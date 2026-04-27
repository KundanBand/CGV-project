cmake_minimum_required(VERSION 3.14)
project(Simple_FPS_OpenGL)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

# Fetch GLFW
FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG        3.3.8
)
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(glfw)

# Fetch GLM
FetchContent_Declare(
    glm
    GIT_REPOSITORY https://github.com/g-truc/glm.git
    GIT_TAG        0.9.9.8
)
FetchContent_MakeAvailable(glm)

# Add our source files
add_executable(Simple_FPS_OpenGL 
    src/main.cpp
    src/glad.c
)

# Include directories
target_include_directories(Simple_FPS_OpenGL PUBLIC 
    include
    ${glfw_SOURCE_DIR}/include
    ${glm_SOURCE_DIR}
)

# Link libraries
target_link_libraries(Simple_FPS_OpenGL PRIVATE glfw)

# Ensure copy of shaders to build directory so executable can find them
add_custom_command(TARGET Simple_FPS_OpenGL POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    "${CMAKE_CURRENT_SOURCE_DIR}/shaders"
    "$<TARGET_FILE_DIR:Simple_FPS_OpenGL>/shaders"
)
