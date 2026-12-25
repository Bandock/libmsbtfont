cmake_minimum_required(VERSION 3.28)
project(libmsbtfont VERSION 0.2.2 LANGUAGES C CXX)

set(LIBRARY_TYPE "STATIC" CACHE STRING "Library type")
set_property(CACHE LIBRARY_TYPE PROPERTY STRINGS "STATIC;SHARED")

if (LIBRARY_TYPE STREQUAL "SHARED")
	set(LIBRARY_TYPE_DEFINE MSBTFONT_SHARED)
endif ()

include(GNUInstallDirs)

set (INCLUDE_INSTALL_DIR "${CMAKE_INSTALL_INCLUDEDIR}/msbtfont" CACHE PATH "Location of include files")

add_library(msbtfont ${LIBRARY_TYPE} src/msbtfont.c)
set_target_properties(msbtfont PROPERTIES VERSION 0.2.2 SOVERSION 0.2.2)
if (LIBRARY_TYPE STREQUAL "SHARED")
	target_compile_definitions(msbtfont PUBLIC MSBTFONT_SHARED)
	if (WIN32)
		target_compile_definitions(msbtfont PUBLIC MSBTFONT_DEVELOPMENT_DLL)
	endif ()
endif ()
target_include_directories(msbtfont PUBLIC
	$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
	$<INSTALL_INTERFACE:include>
)
install(TARGETS msbtfont EXPORT msbtfont
	ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
	LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
	RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
include(CMakePackageConfigHelpers)
install(EXPORT msbtfont NAMESPACE msbtfont:: DESTINATION "${CMAKE_INSTALL_PREFIX}/cmake")
configure_package_config_file(msbtfont-config.cmake.in
	${CMAKE_CURRENT_BINARY_DIR}/msbtfont-config.cmake
	INSTALL_DESTINATION ${CMAKE_INSTALL_PREFIX}/cmake
	PATH_VARS INCLUDE_INSTALL_DIR)
write_basic_package_version_file(
	${CMAKE_CURRENT_BINARY_DIR}/msbtfont-config-version.cmake
	VERSION 0.2.2
	COMPATIBILITY SameMajorVersion)
export(EXPORT msbtfont NAMESPACE msbtfont:: FILE "${CMAKE_CURRENT_BINARY_DIR}/msbtfont-config.cmake")
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/msbtfont-config.cmake.in" "${CMAKE_CURRENT_BINARY_DIR}/msbtfont-config.cmake" @ONLY)
install(FILES include/msbtfont.h DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/msbtfont")
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/msbtfont-config.cmake" "${CMAKE_CURRENT_BINARY_DIR}/msbtfont-config-version.cmake"
	DESTINATION "${CMAKE_INSTALL_PREFIX}/cmake")