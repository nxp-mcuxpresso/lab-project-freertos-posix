# Copyright 2026 NXP
#
# SPDX-License-Identifier: BSD-3-Clause

if (CONFIG_MCUX_COMPONENT_middleware.freertos_posix)
    mcux_component_version(1.1.0)

    mcux_add_include(
        INCLUDES ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include
        INCLUDES ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include/portable
        INCLUDES ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include/portable/nxp
        INCLUDES ../lab-project-freertos-posix-upstream/include
        INCLUDES ../lab-project-freertos-posix-upstream/include/private
    )

    mcux_add_source(
        SOURCES
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX.h
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX_internal.h
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX_types.h
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include/portable/FreeRTOS_POSIX_portable_default.h
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/include/portable/nxp/FreeRTOS_POSIX_portable.h
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_clock.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_mqueue.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_pthread.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_pthread_barrier.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_pthread_cond.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_pthread_mutex.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_sched.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_semaphore.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_timer.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_unistd.c
            ../lab-project-freertos-posix-upstream/FreeRTOS-Plus-POSIX/source/FreeRTOS_POSIX_utils.c
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/errno.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/fcntl.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/mqueue.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/pthread.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/sched.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/semaphore.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/signal.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/sys/types.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/time.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/unistd.h
            ../lab-project-freertos-posix-upstream/include/FreeRTOS_POSIX/utils.h
            ../lab-project-freertos-posix-upstream/include/private/iot_doubly_linked_list.h
    )
endif()
