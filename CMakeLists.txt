cmake_minimum_required(VERSION 3.10)

project(neo7mgps LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Static library
add_library(neo7mgps_static STATIC src/Neo7mGps.cpp)
set_target_properties(neo7mgps_static PROPERTIES OUTPUT_NAME "neo7mgps")

# Shared library
add_library(neo7mgps_shared SHARED src/Neo7mGps.cpp)
set_target_properties(neo7mgps_shared PROPERTIES OUTPUT_NAME "neo7mgps")

# Include paths for both libraries
target_include_directories(neo7mgps_static
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include/neo7mgps>
)
target_include_directories(neo7mgps_shared
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include/neo7mgps>
)

# Install library binaries
install(TARGETS neo7mgps_static neo7mgps_shared
    EXPORT neo7mgpsTargets
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
)

# Install headers under /usr/include/neo7mgps/
install(DIRECTORY include/
    DESTINATION include/neo7mgps
)

# Export CMake config (for find_package)
install(EXPORT neo7mgpsTargets
    FILE neo7mgpsConfig.cmake
    NAMESPACE neo7mgps::
    DESTINATION lib/cmake/neo7mgps
)
