cmake_minimum_required(VERSION 3.22...3.30)

project(OpusMagnumClone VERSION 0.1.0 LANGUAGES CXX)

# Output directories
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")

# Add SDL3 as a subproject
add_subdirectory(vendored/SDL EXCLUDE_FROM_ALL)

# Your executable
add_executable(sdl3_example
    src/main.cpp
)

# Link SDL3
target_link_libraries(sdl3_example PRIVATE SDL3::SDL3)

# C++ standard
target_compile_features(sdl3_example PRIVATE cxx_std_20)