cmake_minimum_required(VERSION 3.20)

project(audio_mte
    VERSION 0.1.0
    DESCRIPTION "Analizador de audio de consola por loopback WASAPI"
    LANGUAGES CXX)

if(NOT WIN32)
    message(FATAL_ERROR "audio-mte usa WASAPI y solo se compila en Windows.")
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(audio_mte
    src/main.cpp
    src/modules/audio_listener/WasapiListener.cpp
    src/modules/audio_analyzer/AudioAnalyzer.cpp
)

target_include_directories(audio_mte PRIVATE src)

if(MSVC)
    # /utf-8: los fuentes llevan comentarios en español con tildes.
    target_compile_options(audio_mte PRIVATE /W4 /EHsc /utf-8)
endif()

target_link_libraries(audio_mte PRIVATE ole32 user32)
