# SPDX-License-Identifier: GPL-2.0

ccflags-y += -I$(srctree)/drivers/iommu
ccflags-y += -I$(srctree)/drivers/misc/mediatek/mtk-interconnect
ccflags-y += -I$(srctree)/drivers/misc/mediatek/qos
obj-$(CONFIG_INTERCONNECT_MTK_EMI) += mtk-emi.o
obj-$(CONFIG_INTERCONNECT_MTK_MMQOS_COMMON) += mmqos-common.o mmqos-md.o
ccflags-y += -I$(srctree)/drivers/misc/mediatek/mmdvfs
ccflags-y += -I$(srctree)/drivers/misc/mediatek/include/mt-plat
mmqos-common-objs += mmqos-mtk.o mmqos-hrt.o
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6873.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6853.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6893.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6983.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6879.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6895.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6855.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mmqos-mt6789.c),)
obj-$(CONFIG_INTERCONNECT_MTK_MMQOS_MT6789) += mmqos-mt6789.o
endif
