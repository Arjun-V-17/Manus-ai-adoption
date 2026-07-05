cmake_minimum_required(VERSION 3.16)
project(ManusAgenticAdoption CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

add_compile_options(-Wall -Wextra)

include_directories(${PROJECT_SOURCE_DIR}/include)

add_library(manus_core
    src/OCREngine.cpp
    src/UIController.cpp
    src/OptimizationEngine.cpp
)

add_executable(manus_adoption_demo src/main.cpp)
target_link_libraries(manus_adoption_demo PRIVATE manus_core)

# Optional test target - only built if tests/ is present.
enable_testing()
add_executable(unit_tests tests/test_optimization_engine.cpp)
target_link_libraries(unit_tests PRIVATE manus_core)
add_test(NAME unit_tests COMMAND unit_tests)
