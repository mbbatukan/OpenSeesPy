#==============================================================================
#
#        OpenSees -- Open System For Earthquake Engineering Simulation
#                Pacific Earthquake Engineering Research Center
#
#==============================================================================

target_sources(OPS_SysOfEqn
    PRIVATE
        MumpsSOE.cpp
        MumpsSolver.cpp
        MumpsParallelSOE.cpp
        MumpsParallelSolver.cpp
    PUBLIC
        MumpsSOE.h
        MumpsSolver.h
        MumpsParallelSOE.h
        MumpsParallelSolver.h
)

target_include_directories(OPS_SysOfEqn PUBLIC ${CMAKE_CURRENT_LIST_DIR})