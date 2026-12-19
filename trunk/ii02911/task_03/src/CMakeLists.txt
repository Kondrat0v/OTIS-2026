add_library(pid_sim_lib STATIC
    plant_models.cpp
    pid_controller.cpp
    simulation.cpp
)

target_include_directories(pid_sim_lib PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/../../task_01/src
)

add_executable(pid_sim_app main.cpp)
target_link_libraries(pid_sim_app PRIVATE pid_sim_lib)
