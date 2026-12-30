cmake_minimum_required(VERSION 3.22)
project(BerryBeatz VERSION 0.1 LANGUAGES CXX OBJCXX)

# Default to an optimised build: unoptimised audio mixing and UI drawing cost several times more CPU.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# OpenGL
find_package(OpenGL REQUIRED)

# GLFW (Homebrew arm64 prefix)
set(GLFW_ROOT "/opt/homebrew/opt/glfw")
find_library(GLFW_LIBRARY glfw HINTS "${GLFW_ROOT}/lib" REQUIRED)
set(GLFW_INCLUDE_DIR "${GLFW_ROOT}/include")

# PortAudio + codec deps
find_package(PkgConfig REQUIRED)
pkg_check_modules(PORTAUDIO REQUIRED portaudio-2.0)
pkg_check_modules(VORBISFILE REQUIRED vorbisfile)
pkg_check_modules(VORBIS REQUIRED vorbis)
pkg_check_modules(OGG REQUIRED ogg)

pkg_check_modules(MPG123 REQUIRED libmpg123)

# OpenMPT soundlib — compiled directly, no pre-built .a needed
set(OPENMPT_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/openmpt")

file(GLOB SOUNDLIB_SOURCES
    ${OPENMPT_ROOT}/soundlib/*.cpp
    ${OPENMPT_ROOT}/soundlib/plugins/*.cpp
    ${OPENMPT_ROOT}/soundlib/plugins/dmo/*.cpp
    ${OPENMPT_ROOT}/sounddsp/*.cpp
    ${OPENMPT_ROOT}/src/openmpt/soundfile_write/*.cpp
    ${OPENMPT_ROOT}/common/*.cpp
)

add_library(soundlib STATIC
    ${SOUNDLIB_SOURCES}
    src/core/openmpt_stubs.cpp
)
target_compile_definitions(soundlib PRIVATE
    LIBOPENMPT_BUILD
    BERRYBEATZ_FILESAVE
    MPT_WITH_MPG123
    MPT_WITH_VORBIS
    MPT_WITH_VORBISFILE
)
target_include_directories(soundlib PUBLIC
    ${OPENMPT_ROOT}
    ${OPENMPT_ROOT}/common
    ${OPENMPT_ROOT}/src
    ${OPENMPT_ROOT}/soundlib/plugins
    ${OPENMPT_ROOT}/src/openmpt/soundfile_write
)
target_include_directories(soundlib PRIVATE
    ${MPG123_INCLUDE_DIRS}
    ${VORBISFILE_INCLUDE_DIRS}
    ${VORBIS_INCLUDE_DIRS}
    ${OGG_INCLUDE_DIRS}
)

# Dear ImGui (with GLFW backend)
set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/external/imgui")
add_library(imgui STATIC
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp
    ${IMGUI_DIR}/backends/imgui_impl_glfw.cpp
)
target_include_directories(imgui PUBLIC
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
    ${GLFW_INCLUDE_DIR}
)

# Main app sources
set(SOURCES
    src/main.cpp
    # core — platform-independent logic
    src/core/AudioEngine.cpp
    src/platform/AudioDeviceMonitor.cpp
    src/core/SoundModule.cpp
    src/core/ModuleController.cpp
    src/core/PatternEditor.cpp
    src/core/Settings.cpp
    src/core/UndoManager.cpp
    src/core/SoundFileOps.cpp
    # ui — ImGui views and widgets
    src/ui/App.cpp
    src/ui/SidebarView.cpp
    src/ui/PropertiesView.cpp
    src/ui/InstrumentView.cpp
    src/ui/SampleView.cpp
    src/ui/SettingsView.cpp
    src/ui/NewModuleDialog.cpp
    src/ui/Toolbar.cpp
    src/ui/LogoView.cpp
    src/ui/TrackerView.cpp
    src/ui/PatternInput.cpp
    # platform — macOS-specific
    src/platform/MidiDevices.mm
    src/platform/MidiEngine.mm
    src/platform/WindowChrome.cpp
    src/platform/CocoaHelpers.mm
    # assets bundled into Resources/
    assets/img/banner.png
    assets/img/speaker.png
    assets/AppIcon.icns
    assets/ttf/Michroma.ttf
    assets/ttf/35px2.ttf
    assets/ttf/terminal-6-mono.ttf
)

add_executable(BerryBeatz MACOSX_BUNDLE
    ${SOURCES}
)

# Mark the Objective-C++ sources explicitly
set_source_files_properties(
    src/platform/MidiDevices.mm
    src/platform/MidiEngine.mm
    src/platform/CocoaHelpers.mm
    PROPERTIES LANGUAGE OBJCXX
)

# Bundle the logo into Resources/
set_source_files_properties(
    assets/img/banner.png
    assets/img/speaker.png
    assets/AppIcon.icns
    assets/ttf/Michroma.ttf
    assets/ttf/35px2.ttf
    assets/ttf/terminal-6-mono.ttf
    PROPERTIES MACOSX_PACKAGE_LOCATION Resources
)

target_include_directories(BerryBeatz PRIVATE
    src
    src/core
    src/ui
    src/platform
    ${GLFW_INCLUDE_DIR}
    ${PORTAUDIO_INCLUDE_DIRS}
    ${MPG123_INCLUDE_DIRS}
)

# SoundModule.cpp and SoundFileOps.cpp include internal soundlib headers directly
set_source_files_properties(
    src/core/SoundModule.cpp
    src/core/SoundFileOps.cpp
    PROPERTIES
    COMPILE_DEFINITIONS "LIBOPENMPT_BUILD"
)

target_link_libraries(BerryBeatz PRIVATE
    OpenGL::GL
    ${GLFW_LIBRARY}
    imgui
    soundlib
    ${PORTAUDIO_LINK_LIBRARIES}
    ${VORBISFILE_LINK_LIBRARIES}
    ${VORBIS_LINK_LIBRARIES}
    ${OGG_LINK_LIBRARIES}
    ${MPG123_LINK_LIBRARIES}
    "-lz"
    "-framework Cocoa"
    "-framework IOKit"
    "-framework CoreAudio"
    "-framework AudioUnit"
    "-framework CoreFoundation"
    "-framework CoreGraphics"
    "-framework ImageIO"
    "-framework CoreMIDI"
)

target_compile_options(BerryBeatz PRIVATE ${PORTAUDIO_CFLAGS_OTHER})

set_target_properties(BerryBeatz PROPERTIES
    MACOSX_BUNDLE_INFO_PLIST "${CMAKE_CURRENT_SOURCE_DIR}/assets/Info.plist"
    MACOSX_BUNDLE_GUI_IDENTIFIER "com.berrybeatz.app"
    MACOSX_BUNDLE_BUNDLE_NAME "BerryBeatz"
    MACOSX_BUNDLE_ICON_FILE "AppIcon"
    MACOSX_BUNDLE_BUNDLE_VERSION "0.1"
    MACOSX_BUNDLE_SHORT_VERSION_STRING "0.1"
)
