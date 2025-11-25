cmake_minimum_required(VERSION 3.16)
project(simulator)

set(CMAKE_CXX_STANDARD 20)
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)

if(APPLE)
    find_library(_system_openal OpenAL)
    if(_system_openal)
        if(_system_openal MATCHES "\\.framework$")
            if(EXISTS "${_system_openal}/OpenAL.tbd")
                set(_openal_binary "${_system_openal}/OpenAL.tbd")
            else()
                set(_openal_binary "${_system_openal}/OpenAL")
            endif()
        else()
            set(_openal_binary "${_system_openal}")
        endif()
        set(OPENAL_LIBRARY "${_system_openal}" CACHE FILEPATH "Path to macOS OpenAL framework" FORCE)
        set(OPENAL_FULL_PATH "${_openal_binary}" CACHE FILEPATH "Path to the actual OpenAL binary" FORCE)
    endif()
endif()

include(FetchContent)
set(FETCHCONTENT_UPDATES_DISCONNECTED TRUE)
FetchContent_Declare(SFML
    GIT_REPOSITORY https://github.com/SFML/SFML.git
    GIT_TAG 2.6.x)
FetchContent_MakeAvailable(SFML)

add_executable(simulator src/main.cpp)
target_link_libraries(simulator sfml-graphics sfml-window sfml-system sfml-audio)

if(APPLE AND TARGET OpenAL::OpenAL)
    # Homebrew installs an OpenAL headers symlink that CMake sometimes accepts
    # as the library path; override it with the real framework so linking works.
    get_target_property(_openal_location OpenAL::OpenAL IMPORTED_LOCATION)
    if(_openal_location AND IS_DIRECTORY "${_openal_location}")
        find_library(_system_openal OpenAL)
        if(_system_openal)
            if(_system_openal MATCHES "\\.framework$")
                if(EXISTS "${_system_openal}/OpenAL.tbd")
                    set(_system_openal "${_system_openal}/OpenAL.tbd")
                else()
                    set(_system_openal "${_system_openal}/OpenAL")
                endif()
            endif()
            set_target_properties(OpenAL::OpenAL PROPERTIES
                    IMPORTED_LOCATION "${_system_openal}")
        endif()
    endif()
endif()
