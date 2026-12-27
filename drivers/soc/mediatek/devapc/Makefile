# SPDX-License-Identifier: GPL-2.0

ifeq ($(CONFIG_MTK_GCOV_KERNEL),y)
GCOV_PROFILE := y
endif

obj-$(CONFIG_DEVAPC_ARCH_MULTI) += device-apc-common.o
device-apc-common-$(CONFIG_DEVAPC_ARCH_MULTI) += devapc-mtk-multi-ao.o

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6789.c),)
obj-$(CONFIG_DEVAPC_MT6789) += device-apc-mt6789.o
device-apc-mt6789-$(CONFIG_DEVAPC_MT6789) += devapc-mt6789.o
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6833.c),)
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6853.c),)
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6855.c),)
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6873.c),)
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6879.c),)
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6893.c),)
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6895.c),)
endif

ifneq ($(wildcard $(srctree)/$(src)/devapc-mt6983.c),)
endif
