
cmake_minimum_required (VERSION 3.25)

project (TCP-UDP-Proxy LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

set(SOURCE_FILES
  "src/args.cpp"
  "src/common.cpp"
  "src/faraway_proxy.cpp"
  "src/io_service_pool.cpp"
  "src/ip_proxy.cpp"
  "src/ServerArgsBase.cpp"
  "src/shared_data.cpp"
  "src/tcp_proxy.cpp"
  "src/trackerr.cpp"
  "src/type.cpp"
  "src/udp_proxy.cpp"
  "src/watch.cpp"
  "src/xdaemon.cpp"
  "src/xmisc.cpp"
  "src/xrandom.cpp"
  "src/xthread.cpp"
)

set(HEADER_FILES
  "src/args.h"
  "src/buffer.h"
  "src/common.h"
  "src/io_service_pool.h"
  "src/ip_proxy.h"
  "src/ServerArgsBase.h"
  "src/shared_data.h"
  "src/tcp_proxy.h"
  "src/trackerr.h"
  "src/type.h"
  "src/udp_proxy.h"
  "src/watch.h"
  "src/xassert.h"
  "src/xdaemon.h"
  "src/xfstream.h"
  "src/xmisc.h"
  "src/xpath.h"
  "src/xrandom.h"
  "src/xthread.h"
  "src/xtokens.h"
  "src/xttime.h"
)

# find_package(Threads REQUIRED)
find_package(Boost REQUIRED COMPONENTS filesystem program_options thread)

add_executable (${PROJECT_NAME} ${SOURCE_FILES} ${HEADER_FILES})

include_directories(${PROJECT_NAME} ${Boost_INCLUDE_DIRS})

target_link_libraries(${PROJECT_NAME} Boost::filesystem Boost::program_options Boost::thread)
