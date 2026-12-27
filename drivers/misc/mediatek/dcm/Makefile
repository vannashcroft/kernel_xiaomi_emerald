ccflags-y += -I$(srctree)/include/linux/soc/mediatek/
ccflags-y += -I$(srctree)/drivers/misc/mediatek/dcm/include/

# Core
obj-$(CONFIG_MTK_DCM_COMMON)	+= mtk_dcm.o

# SoC Drivers
ifneq ($(wildcard $(srctree)/$(src)/mt6983_dcm_autogen.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mt6879_dcm_autogen.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mt6895_dcm_autogen.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mt6855_dcm_autogen.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mt6833_dcm_autogen.c),)
endif
ifneq ($(wildcard $(srctree)/$(src)/mt6789_dcm_autogen.c),)
obj-$(CONFIG_MTK_DCM_MT6789) += mt6789_dcm.o
mt6789_dcm-objs := mt6789_dcm_internal.o mt6789_dcm_autogen.o
endif
