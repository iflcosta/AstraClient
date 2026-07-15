cmake_minimum_required(VERSION 3.22)

# Match the static vcpkg triplet while still using the debug CRT for Debug builds.
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

project(AstraClient C CXX)

# Configure output directories for all build configurations
foreach(CONFIG Debug Release RelWithDebInfo MinSizeRel)
    string(TOUPPER ${CONFIG} CONFIG_UPPER)
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY_${CONFIG_UPPER} "${CMAKE_SOURCE_DIR}")
    set(CMAKE_PDB_OUTPUT_DIRECTORY_${CONFIG_UPPER} "${CMAKE_SOURCE_DIR}")
endforeach()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Set default build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Release")
endif()

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")

# Build options
option(FRAMEWORK_SOUND "Use SOUND" ON)
option(FRAMEWORK_GRAPHICS "Use GRAPHICS" ON)
option(FRAMEWORK_XML "Use XML" ON)
option(FRAMEWORK_NET "Use NET" ON)
option(CRASH_HANDLER "Generate crash reports" ON)

set(BUILD_COMMIT "devel" CACHE STRING "Git commit string used in diagnostics")
set(BUILD_REVISION 0 CACHE STRING "Git revision used in diagnostics")

# Find dependencies provided by vcpkg
find_package(Boost REQUIRED COMPONENTS system filesystem iostreams asio lockfree process program_options uuid variant)
find_package(ZLIB REQUIRED)
find_package(BZip2 REQUIRED)
find_package(OpenSSL REQUIRED)
find_package(libzip CONFIG REQUIRED)
find_package(LuaJIT REQUIRED)
find_package(PhysFS REQUIRED)
find_package(Ogg CONFIG REQUIRED)
find_package(Vorbis CONFIG REQUIRED)
find_package(OpenAL CONFIG REQUIRED)
find_package(GLEW CONFIG REQUIRED)
find_package(OpenGL REQUIRED)
find_package(Protobuf REQUIRED)
find_package(nlohmann_json CONFIG REQUIRED)
find_package(Freetype REQUIRED)
find_package(LibLZMA REQUIRED)

# Create executable target
add_executable(${PROJECT_NAME}
    src/main.cpp 
    src/otcicon.rc
)

# Include source directories containing additional targets and source files
include(src/framework/CMakeLists.txt)
include(src/client/CMakeLists.txt)

# Generate protobuf source files
set(PROTO_GEN_DIR "${CMAKE_BINARY_DIR}/generated/proto")
file(MAKE_DIRECTORY "${PROTO_GEN_DIR}")

protobuf_generate(
    TARGET ${PROJECT_NAME}
    LANGUAGE cpp
    PROTOC_OUT_DIR "${PROTO_GEN_DIR}"
    IMPORT_DIRS "${CMAKE_CURRENT_SOURCE_DIR}/src"
    PROTOS
        src/client/proto/appearances.proto
        src/client/proto/staticdata.proto
)

# Target include directories
target_include_directories(${PROJECT_NAME} PRIVATE
    src
    src/framework
    src/client
    ${PROTO_GEN_DIR}
    ${PROTO_GEN_DIR}/client/proto
    ${LUAJIT_INCLUDE_DIR}
    ${PHYSFS_INCLUDE_DIR}
)

# Preprocessor definitions
target_compile_definitions(${PROJECT_NAME} PRIVATE
    _WIN32_WINNT=0x0A00
    NOMINMAX
    WITH_ENCRYPTION
    CLIENT
    BUILD_TYPE="${CMAKE_BUILD_TYPE}"
    BUILD_COMMIT="${BUILD_COMMIT}"
    BUILD_REVISION=${BUILD_REVISION}
    GLEW_STATIC
)

if(FRAMEWORK_SOUND)
    target_compile_definitions(${PROJECT_NAME} PRIVATE FW_SOUND)
endif()

if(FRAMEWORK_GRAPHICS)
    target_compile_definitions(${PROJECT_NAME} PRIVATE FW_GRAPHICS)
endif()

if(FRAMEWORK_XML)
    target_compile_definitions(${PROJECT_NAME} PRIVATE FW_XML)
endif()

if(FRAMEWORK_NET)
    target_compile_definitions(${PROJECT_NAME} PRIVATE FW_NET)
endif()

if(CRASH_HANDLER)
    target_compile_definitions(${PROJECT_NAME} PRIVATE CRASH_HANDLER)
endif()

# Compiler warning, optimization, and subsystem link flags
if(MSVC)
    target_compile_options(${PROJECT_NAME} PRIVATE /bigobj)
    set_target_properties(${PROJECT_NAME} PROPERTIES WIN32_EXECUTABLE TRUE)
    target_link_options(${PROJECT_NAME} PRIVATE "/ENTRY:mainCRTStartup")
endif()

# Link required libraries
target_link_libraries(${PROJECT_NAME} PRIVATE
    Boost::system
    Boost::filesystem
    Boost::iostreams
    Boost::program_options
    OpenSSL::SSL
    OpenSSL::Crypto
    libzip::zip
    ZLIB::ZLIB
    BZip2::BZip2
    Freetype::Freetype
    protobuf::libprotobuf
    nlohmann_json::nlohmann_json
    GLEW::glew_s
    OpenGL::GL
    Ogg::ogg
    Vorbis::vorbis
    Vorbis::vorbisfile
    OpenAL::OpenAL
    LibLZMA::LibLZMA
)

# Libraries used directly by the Windows platform, networking and crash code.
# Keep these explicit: they were part of the former Visual Studio build and are
# not all supplied transitively by Boost or the default MSVC linker settings.
if(WIN32)
    target_link_libraries(${PROJECT_NAME} PRIVATE
        bcrypt
        dbghelp
        iphlpapi
        mswsock
        psapi
        shlwapi
        winmm
        ws2_32
    )
endif()

# Link LuaJIT library
if(LUAJIT_LIBRARY)
    target_link_libraries(${PROJECT_NAME} PRIVATE ${LUAJIT_LIBRARY})
else()
    target_link_libraries(${PROJECT_NAME} PRIVATE luajit)
endif()

# Link PhysFS
if(PHYSFS_LIBRARY)
    target_link_libraries(${PROJECT_NAME} PRIVATE ${PHYSFS_LIBRARY})
else()
    target_link_libraries(${PROJECT_NAME} PRIVATE physfs)
endif()
