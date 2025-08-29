cmake_minimum_required(VERSION 4.0)
project(EX2 C)

set(CMAKE_C_STANDARD 23)

add_executable(EX2 main.c
        input.c
        read_grid.c
        metric_coefficient.c
        boundary_conditions.c
        RHS.c
        LHS.c)
