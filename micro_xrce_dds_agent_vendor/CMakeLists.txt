cmake_minimum_required(VERSION 3.5)
project(micro_xrce_dds_agent_vendor NONE)

find_package(ament_cmake REQUIRED)

include(ExternalProject)

# Define installation directories
set(MICRO_XRCE_DDS_AGENT_INSTALL_DIR ${CMAKE_CURRENT_BINARY_DIR}/install)

ExternalProject_Add(micro_xrce_dds_agent_ep
  # Point to your local sibling folder instead of Git
  SOURCE_DIR
    "${CMAKE_CURRENT_SOURCE_DIR}/../Micro-XRCE-DDS-Agent"
  PREFIX
    ${CMAKE_CURRENT_BINARY_DIR}/micro_xrce_dds_agent_src
  INSTALL_DIR
    ${MICRO_XRCE_DDS_AGENT_INSTALL_DIR}
  CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=<INSTALL_DIR>
    -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
    -DUAGENT_BUILD_EXECUTABLE:BOOL=OFF
    -DUAGENT_USE_SYSTEM_FASTDDS:BOOL=ON
    -DUAGENT_USE_SYSTEM_FASTCDR:BOOL=ON
    -DUAGENT_USE_SYSTEM_LOGGER:BOOL=OFF
    -DUAGENT_CED_PROFILE:BOOL=OFF
    -DUAGENT_P2P_PROFILE:BOOL=OFF
    -DUAGENT_ISOLATED_INSTALL:BOOL=OFF
)

# Export the necessary CMake variables for other packages to find this
# We need to create a config file for find_package
# Use the actual install directory of the external project
set(MICRO_XRCE_DDS_AGENT_INSTALL_PREFIX_FOR_CONFIG "${CMAKE_INSTALL_PREFIX}")

# Generate a CMake config file for other packages to find this vendor package
# This is a simplified version, a real vendor package might generate more comprehensive config files
configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/micro_xrce_dds_agent_vendor-config.cmake.in"
  "${CMAKE_CURRENT_BINARY_DIR}/microxrcedds_agent-config.cmake"
  @ONLY
)

install(FILES "${CMAKE_CURRENT_BINARY_DIR}/microxrcedds_agent-config.cmake"
  DESTINATION "share/microxrcedds_agent/cmake"
)

install(
  DIRECTORY ${MICRO_XRCE_DDS_AGENT_INSTALL_DIR}/lib/
  DESTINATION lib
  FILES_MATCHING
  PATTERN "*.so*"
)

install(
  DIRECTORY ${MICRO_XRCE_DDS_AGENT_INSTALL_DIR}/include/
  DESTINATION include
)

ament_package()