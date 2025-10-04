cmake_minimum_required(VERSION 3.31.6)


project(COOKIE_CLICKER_SFML
VERSION 0.1.0
LANGUAGES CXX)

#global settings
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED 17)

#project vars
set(GAME_EXE "CookieClicker")

include(FetchContent)

#fetch SFML
FetchContent_Declare(
	SFML
	GIT_REPOSITORY https://github.com/SFML/SFML
	GIT_TAG 3.0.2
	GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(SFML)

#fetch TGUI
set(TGUI_BACKEND "SFML_GRAPHICS")
FetchContent_Declare(
	TGUI
	GIT_REPOSITORY https://github.com/texus/TGUI
	GIT_TAG v1.11.0
	GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(TGUI)

#fetch IM_GUI
FetchContent_Declare(
	IMGUI
	GIT_REPOSITORY https://github.com/ocornut/imgui
	GIT_TAG v1.91.1
	GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(IMGUI)

#fetch SFML_Imgui
FetchContent_Declare(
	SFML_IMGUI
	GIT_REPOSITORY https://github.com/SFML/imgui-sfml
	GIT_TAG v3.0
	GIT_SHALLOW TRUE
)

set(IMGUI_SFML_FIND_SFML OFF)
set(IMGUI_DIR ${imgui_SOURCE_DIR})

FetchContent_MakeAvailable(SFML_IMGUI)



add_executable(${GAME_EXE} "src/main.cpp")
target_include_directories(${GAME_EXE} PRIVATE "include/")
target_precompile_headers(${GAME_EXE} PRIVATE "include/PCH.hpp")
target_link_libraries(${GAME_EXE} PRIVATE sfml-system sfml-window sfml-graphics sfml-audio TGUI::TGUI ImGui-SFML::ImGui-SFML)

add_subdirectory(src)