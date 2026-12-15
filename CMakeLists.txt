cmake_minimum_required(VERSION 3.28)

project(Parallel-Computing-Cuda-C LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CUDA_STANDARD 17)
set(CMAKE_CUDA_STANDARD_REQUIRED ON)

# Target architecture. Override on the command line for your own GPU, e.g.
#   cmake -B build -DCMAKE_CUDA_ARCHITECTURES=86
# The default is sm_75 so that CI (no GPU) and the Colab T4 can build it.
if(NOT DEFINED CMAKE_CUDA_ARCHITECTURES)
    set(CMAKE_CUDA_ARCHITECTURES 75)
endif()

# add_example(<target> <source>)
function(add_example target)
    add_executable(${target} ${ARGN})
    target_include_directories(${target} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
endfunction()

# Chapter04/solution.cu is a reading excerpt that concatenates six separate
# "int main()" snippets in one file, so it is not a buildable single program
# and is intentionally not part of this target list.

# Chapter 7: global / constant / local memory.
add_example(chapter07-constant-memory Chapter07/constant_memory.cu)
add_example(chapter07-global-memory Chapter07/global_memory.cu)
add_example(chapter07-local-memory Chapter07/local_memory.cu)

# Chapter 9: unified memory.
add_example(chapter09-unified-normal Chapter09/Unified_normal.cu)
add_example(chapter09-unified-prefetch Chapter09/Unified_prefetch.cu)
add_example(chapter09-solution Chapter09/solution.cu)

# Chapter 10: pinned memory.
add_example(chapter10-pinned-memory Chapter10/pinned_memory.cu)
add_example(chapter10-solution Chapter10/solution.cu)

# Chapter 11: streams.
add_example(chapter11-streaming Chapter11/streaming.cu)
add_example(chapter11-stream-v2 Chapter11/streamV2.cu)

# Chapter 12: data hazards and synchronization.
add_example(chapter12-data-hazard Chapter12/data_hazard.cu)

# Chapter 13: atomic functions.
add_example(chapter13-atomic Chapter13/atomic.cu)

# Chapter 14: shared memory.
add_example(chapter14-shared Chapter14/shared.cu)
