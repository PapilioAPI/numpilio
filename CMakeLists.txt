cmake_minimum_required(VERSION 3.26)
project(papilio_numeric_python LANGUAGES C)

find_package(Python3 3.11 REQUIRED COMPONENTS Interpreter Development.SABIModule)

execute_process(
    COMMAND "${Python3_EXECUTABLE}" -c [=[
from importlib.metadata import distribution
from pathlib import Path

import scipy_openblas32 as blas

package = distribution("scipy-openblas32")
license_path = next(p for p in package.files if p.as_posix().endswith("licenses/LICENSE.txt"))
print(Path(blas.get_include_dir()).as_posix())
print((Path(blas.get_lib_dir()) / blas.get_library(fullname=True)).as_posix())
print(Path(package.locate_file(license_path)).as_posix())
]=]
    OUTPUT_VARIABLE openblas_paths
    OUTPUT_STRIP_TRAILING_WHITESPACE
    COMMAND_ERROR_IS_FATAL ANY
)
string(REPLACE "\n" ";" openblas_paths "${openblas_paths}")
list(GET openblas_paths 0 openblas_include)
list(GET openblas_paths 1 openblas_library)
list(GET openblas_paths 2 openblas_license)

add_subdirectory(native)

Python3_add_library(_core MODULE USE_SABI 3.11 WITH_SOABI
    bindings/buffer.c bindings/core.c bindings/numeric.c bindings/reduce.c
    bindings/scan.c bindings/cast.c bindings/blas.c bindings/quantile.c)
target_compile_features(_core PRIVATE c_std_11)
target_link_libraries(_core PRIVATE papilio_numeric)

# Keep the loader independent of the temporary Python build environment.
set(package_dir papilio_numeric/_internal)
if(APPLE)
    set_target_properties(_core PROPERTIES INSTALL_RPATH "@loader_path")
elseif(UNIX)
    set_target_properties(_core PROPERTIES INSTALL_RPATH "$ORIGIN")
endif()
install(TARGETS _core DESTINATION ${package_dir})
if(WIN32)
    get_filename_component(blas_dir "${openblas_library}" DIRECTORY)
    file(GLOB blas_runtime "${blas_dir}/*.dll" "${blas_dir}/../bin/*.dll")
    install(FILES ${blas_runtime} DESTINATION ${package_dir})
else()
    install(FILES "${openblas_library}" DESTINATION ${package_dir})
endif()
install(FILES "${openblas_license}" DESTINATION ${package_dir}/licenses
        RENAME OpenBLAS.txt)
