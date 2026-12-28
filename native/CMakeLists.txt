cmake_minimum_required(VERSION 3.26)
project(numpilio LANGUAGES C)

add_library(numpilio STATIC
    src/numeric.c src/reduce.c src/scan.c src/cast.c src/blas.c src/quantile.c)
target_include_directories(numpilio PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include")
set_target_properties(numpilio PROPERTIES
    C_STANDARD 11 C_STANDARD_REQUIRED YES C_EXTENSIONS NO POSITION_INDEPENDENT_CODE YES)
if(openblas_library)
    target_compile_definitions(numpilio PRIVATE NUM_USE_OPENBLAS)
    target_include_directories(numpilio SYSTEM PRIVATE "${openblas_include}")
    target_link_libraries(numpilio PUBLIC "${openblas_library}")
endif()
if(UNIX)
    target_link_libraries(numpilio PUBLIC m)
endif()

if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
    add_executable(numeric_kernels tests/test_kernels.c)
    target_link_libraries(numeric_kernels PRIVATE numpilio)
    add_test(NAME numeric_kernels COMMAND numeric_kernels)
endif()
