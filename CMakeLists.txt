cmake_minimum_required(VERSION 3.18)

project(pulp-nnx
	VERSION 0.3.0
	DESCRIPTION "Kernel library for PULP-based NN accelerators."
	LANGUAGES C)

add_library(pulp-nnx STATIC)

target_sources(pulp-nnx PRIVATE util/pulp_nnx_util.c util/hwpe.c)
target_include_directories(pulp-nnx PUBLIC inc util)

option(USE_NE16 "Use the NE16 accelerator.")
option(USE_NEUREKA "Use the N-EUREKA accelerator.")
option(USE_NEUREKA_V2 "Use the N-EUREKA v2 accelerator.")

if (NOT ${USE_NE16} AND NOT ${USE_NEUREKA} AND NOT ${USE_NEUREKA_V2})
	message(FATAL_ERROR "[PULP-NNX] No accelerator in use. Please set an appropriate USE_<acc> option.")
endif()

if (${USE_NE16})
	message(STATUS "[PULP-NNX] Using the NE16 accelerator.")
	target_sources(pulp-nnx
		PRIVATE
			ne16/bsp/ne16_pulp_bsp.c
			ne16/hal/ne16.c
			ne16/hal/ne16_task.c
			src/pulp_nnx_ne16.c
		)
	target_include_directories(pulp-nnx
		PUBLIC
			ne16/bsp
			ne16/hal
			ne16/gvsoc
		)
endif()

if (${USE_NEUREKA})
	set(NEUREKA_BSP "siracusa" CACHE STRING "NEUREKA BSP variant to use (astral, siracusa, pulp_cluster, testbench).")
	set_property(CACHE NEUREKA_BSP PROPERTY STRINGS astral siracusa pulp_cluster testbench)

	if (NEUREKA_BSP STREQUAL "astral")
		set(NEUREKA_BSP_SRC neureka/bsp/astral/neureka_astral_bsp.c)
		set(NEUREKA_BSP_INC neureka/bsp/astral)
		set(NEUREKA_BSP_DEFINE NNX_NEUREKA_ASTRAL)
	elseif (NEUREKA_BSP STREQUAL "siracusa")
		set(NEUREKA_BSP_SRC neureka/bsp/siracusa/neureka_siracusa_bsp.c)
		set(NEUREKA_BSP_INC neureka/bsp/siracusa)
		set(NEUREKA_BSP_DEFINE "")
	elseif (NEUREKA_BSP STREQUAL "pulp_cluster")
		set(NEUREKA_BSP_SRC neureka/bsp/pulp_cluster/neureka_pulp_cluster_bsp.c)
		set(NEUREKA_BSP_INC neureka/bsp/pulp_cluster)
		set(NEUREKA_BSP_DEFINE NNX_NEUREKA_PULP_CLUSTER)
	elseif (NEUREKA_BSP STREQUAL "testbench")
		set(NEUREKA_BSP_SRC neureka/bsp/testbench/neureka_testbench_bsp.c)
		set(NEUREKA_BSP_INC neureka/bsp/testbench)
		set(NEUREKA_BSP_DEFINE NNX_NEUREKA_TESTBENCH)
	else()
		message(FATAL_ERROR "[PULP-NNX] Unknown NEUREKA_BSP value '${NEUREKA_BSP}'. Valid options: astral, siracusa, pulp_cluster, testbench.")
	endif()

	if (NEUREKA_BSP_DEFINE)
		target_compile_definitions(pulp-nnx PUBLIC ${NEUREKA_BSP_DEFINE})
	endif()

	message(STATUS "[PULP-NNX] Using the N-EUREKA accelerator with BSP: ${NEUREKA_BSP}.")
	target_sources(pulp-nnx
		PRIVATE
			${NEUREKA_BSP_SRC}
			neureka/hal/neureka.c
			neureka/hal/neureka_task.c
			src/pulp_nnx_neureka.c
		)
	target_include_directories(pulp-nnx
		PUBLIC
			neureka/bsp
			${NEUREKA_BSP_INC}
			neureka/hal
			neureka/gvsoc
		)
endif()

if (${USE_NEUREKA_V2})
	message(STATUS "[PULP-NNX] Using the N-EUREKA v2 accelerator.")
	target_sources(pulp-nnx
		PRIVATE
			neureka_v2/bsp/neureka_v2_siracusa_bsp.c
			neureka_v2/hal/neureka_v2.c
			neureka_v2/hal/neureka_v2_task.c
			src/pulp_nnx_neureka_v2.c
		)
	target_include_directories(pulp-nnx
		PUBLIC
			neureka_v2/bsp
			neureka_v2/hal
			neureka_v2/gvsoc
		)
endif()
