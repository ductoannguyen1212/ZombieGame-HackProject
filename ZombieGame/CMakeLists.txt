cmake_minimum_required(VERSION 3.20)
project(ZombieGame LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# find SFML
find_package(SFML 2.6 REQUIRED COMPONENTS system window graphics audio)

add_executable(ZombieGame 
    src/main.cpp
    src/Game.cpp
    src/Player.cpp
    src/Zombie.cpp
)

target_link_libraries(ZombieGame PRIVATE 
    sfml-system 
    sfml-window 
    sfml-graphics 
    sfml-audio
)

# Copy assets to build folder(if have)
add_custom_command(TARGET ZombieGame POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    ${CMAKE_SOURCE_DIR}/assets $<TARGET_FILE_DIR:ZombieGame>/assets)