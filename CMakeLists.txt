# Root CML file

cmake_minimum_required(VERSION 3.22)

project(
  Steak
  VERSION 1.0.0
  LANGUAGES CXX)

# Add sub dirs

# Variables/flags

add_subdirectory(Editor)
add_subdirectory(Engine)
add_subdirectory(Games)
