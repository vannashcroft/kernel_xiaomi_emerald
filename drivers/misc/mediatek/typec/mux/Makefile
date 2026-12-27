# SPDX-License-Identifier: GPL-2.0

ccflags-y += -I$(srctree)/drivers/usb/typec
ccflags-y += -I$(srctree)/drivers/misc/mediatek/typec/inc
ccflags-y += -I$(srctree)/drivers/misc/mediatek/typec/tcpc/inc

obj-$(CONFIG_MTK_USB_TYPEC_MUX) += mux_switch.o
ifneq ($(wildcard $(srctree)/$(src)/k6983v1_64_alpha),)
endif

