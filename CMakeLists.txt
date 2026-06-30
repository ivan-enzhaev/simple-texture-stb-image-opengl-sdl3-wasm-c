set(CMAKE_BUILD_TYPE "Debug")

cmake_minimum_required(VERSION 3.21)
project(simple-texture-stb-image-opengl-sdl3-wasm-c)

# Set the C standard
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(SDL3_DIR "C:/libs/SDL3-devel-3.4.10-wasm/lib/cmake/SDL3")

find_package(SDL3 REQUIRED)

add_executable(app)

target_include_directories(app PRIVATE C:/libs/stb_image-2.30/include)

# Add source code to the project
target_sources(app
    PRIVATE
    src/main.c
)

# Emscripten Linker Options for WebGL 2.0 / OpenGL ES 3.0
target_link_options(app PRIVATE 
    "-sUSE_SDL=0"
    "-sMAX_WEBGL_VERSION=2"
    "-sMIN_WEBGL_VERSION=2"
    "-sFULL_ES3=1"
    "SHELL:--embed-file ${CMAKE_CURRENT_SOURCE_DIR}/assets/images/right-arrow.png@/assets/images/right-arrow.png"
)

target_link_libraries(app PRIVATE SDL3::SDL3)
