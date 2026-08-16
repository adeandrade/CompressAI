cmake_minimum_required(VERSION 3.15...4.2)
project(
  compressai
  LANGUAGES CXX)

set(PYBIND11_FINDPYTHON ON)
find_package(pybind11 CONFIG REQUIRED)

pybind11_add_module(_CXX compressai/cpp_exts/ops/ops.cpp)
install(TARGETS _CXX DESTINATION compressai)

pybind11_add_module(ans compressai/cpp_exts/rans/rans_interface.cpp)
target_include_directories(ans PRIVATE compressai/cpp_exts/rans third_party/ryg_rans)
install(TARGETS ans DESTINATION compressai)
