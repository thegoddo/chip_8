cmake_minimum_required(VERSION 3.14)
project(chip8)

set(CMAKE_CXX_STANDARD 11)

# Find the libraries you installed via DNF
find_package(SDL2 REQUIRED)

# Include the source directory so .cpp files can find headers
include_directories(Source)
include_directories(${SDL2_INCLUDE_DIRS})

add_executable(
  chip8
  Source/Chip8.cpp
  Source/Main.cpp
  Source/Platform.cpp
)

# Link SDL2 to your executable
target_link_libraries(chip8 PRIVATE ${SDL2_LIBRARIES})
