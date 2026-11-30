# template_plaited: Plaited stereotomy: floors, arches and domes of interlocking blocks, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/plaited: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_plaited CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_plaited: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Templates this one builds on
# ═══════════════════════════════════════════════════════════════════════════
# Inside wood they are added before this one; alone, each comes from ../template_<name> beside this repository or a
# clone of its main, and brings the templates it needs itself.
include(FetchContent)
foreach(template IN ITEMS reciprocal)
    if(TARGET template_${template})
        continue()
    endif()
    if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../template_${template}/CMakeLists.txt")
        add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/../template_${template}" "${CMAKE_BINARY_DIR}/template_${template}")
    else()
        FetchContent_Declare(template_${template}
            GIT_REPOSITORY https://github.com/petrasvestartas/template_${template}.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
        )
        FetchContent_MakeAvailable(template_${template})
    endif()
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/plaited/...`, the same path as inside wood.
add_library(template_plaited STATIC
    src/templates/plaited/plaited.cpp
    src/templates/plaited/plaited_guide.cpp
)
target_include_directories(template_plaited PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_plaited PUBLIC $<COMPILE_ONLY:wood_core> template_reciprocal)
if(NOT MSVC)
    target_compile_options(template_plaited PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_plaited REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_PLAITED_EXAMPLES
    templates_plaited_1_flat_floor
    templates_plaited_2_arch
    templates_plaited_3_dome
    templates_plaited_4_hotwire_blocks
    templates_plaited_5_reciprocal_arch
)
foreach(example IN LISTS TEMPLATE_PLAITED_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_plaited)
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# Tests
# ═══════════════════════════════════════════════════════════════════════════
# Each throws with what it measured when a check fails; ctest runs them, from this repository's root.
foreach(test IN ITEMS plaited_elements plaited_assembly)
    ADD_EXE(${test} tests/${test}.cpp)
    target_link_libraries(${test} PRIVATE template_plaited)
    add_test(NAME ${test} COMMAND $<TARGET_FILE:${test}> WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
    set_tests_properties(${test} PROPERTIES LABELS template)
endforeach()
