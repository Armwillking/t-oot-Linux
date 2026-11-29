EXTRA_CFLAGS += -O3

EXTRA_CFLAGS += -Wno-unused-variable
EXTRA_CFLAGS += -Wno-unused-value
EXTRA_CFLAGS += -Wno-unused-label
EXTRA_CFLAGS += -Wno-unused-parameter
EXTRA_CFLAGS += -Wno-unused-function
EXTRA_CFLAGS += -Wno-unused
EXTRA_CFLAGS += -Wno-implicit-fallthrough

GCC_VER_49 := $(shell echo `$(CC) -dumpversion | cut -f1-2 -d.` \>= 4.9 | bc )
ifeq ($(GCC_VER_49),1)
EXTRA_CFLAGS += -Wno-date-time	# Fix compile error && warning on gcc 4.9 and later
endif
pwd_path := $(shell pwd)
src := $(pwd_path)/../../../../kernel/linux-5.4/drivers/net/wireless/rtl8821cu
EXTRA_CFLAGS += -I$(src)/include -I$(src)/core/crypto -I$(src)/platform -I$(src)/hal/halmac -I$(src)/hal/phydm
EXTRA_CFLAGS += -DCONFIG_BT_COEXIST
EXTRA_CFLAGS += -DCONFIG_EFUSE_CONFIG_FILE
EXTRA_CFLAGS += -DEFUSE_MAP_PATH=\"/system/etc/wifi/wifi_efuse_8821cu.map\"
EXTRA_CFLAGS += -DWIFIMAC_PATH=\"/data/wifimac.txt\"
EXTRA_CFLAGS += -DCONFIG_LOAD_PHY_PARA_FROM_FILE
EXTRA_CFLAGS += -DREALTEK_CONFIG_PATH=\"/lib/firmware/\"
EXTRA_CFLAGS += -DCONFIG_TXPWR_BY_RATE_EN=1
EXTRA_CFLAGS += -DCONFIG_TXPWR_LIMIT_EN=0
EXTRA_CFLAGS += -DCONFIG_RTW_ADAPTIVITY_EN=0
EXTRA_CFLAGS += -DCONFIG_RTW_ADAPTIVITY_MODE=0
EXTRA_CFLAGS += -DHIGH_ACTIVE_HST2DEV=0
EXTRA_CFLAGS += -DCONFIG_BR_EXT
EXTRA_CFLAGS += '-DCONFIG_BR_EXT_BRNAME="'br0'"'
EXTRA_CFLAGS += -DCONFIG_WIFI_MONITOR
EXTRA_CFLAGS += -DCONFIG_RTW_NAPI
EXTRA_CFLAGS += -DCONFIG_RTW_GRO
EXTRA_CFLAGS += -DCONFIG_RTW_NETIF_SG
EXTRA_CFLAGS += -DCONFIG_MP_VHT_HW_TX_MODE
EXTRA_CFLAGS += -DCONFIG_LITTLE_ENDIAN
EXTRA_CFLAGS += -DCONFIG_IOCTL_CFG80211 -DRTW_USE_CFG80211_STA_EVENT
EXTRA_CFLAGS += -DDM_ODM_SUPPORT_TYPE=0x04
EXTRA_CFLAGS += -DCONFIG_RTL8821C

EXTRA_CFLAGS += -I$(src)/include
EXTRA_LDFLAGS += --strip-debug
EXTRA_CFLAGS += -I$(src)/hal/btc
EXTRA_CFLAGS += -I$(src)/platform
EXTRA_CFLAGS += -I$(src)/hal/phydm

obj-m := 8821cu.o

_PLATFORM_FILES := platform/platform_ops.o
8821cu-y += $(_PLATFORM_FILES)


_OS_INTFS_FILES :=	os_dep/osdep_service.o \
			os_dep/linux/os_intfs.o \
			os_dep/linux/usb_intf.o \
			os_dep/linux/usb_ops_linux.o \
			os_dep/linux/ioctl_linux.o \
			os_dep/linux/xmit_linux.o \
			os_dep/linux/mlme_linux.o \
			os_dep/linux/recv_linux.o \
			os_dep/linux/ioctl_cfg80211.o \
			os_dep/linux/rtw_cfgvendor.o \
			os_dep/linux/wifi_regd.o \
			os_dep/linux/rtw_android.o \
			os_dep/linux/rtw_proc.o \
			os_dep/linux/rtw_rhashtable.o
8821cu-y += $(_OS_INTFS_FILES)


_PHYDM_FILES := hal/phydm/phydm_debug.o	\
								hal/phydm/phydm_antdiv.o\
								hal/phydm/phydm_soml.o\
								hal/phydm/phydm_smt_ant.o\
								hal/phydm/phydm_antdect.o\
								hal/phydm/phydm_interface.o\
								hal/phydm/phydm_phystatus.o\
								hal/phydm/phydm_hwconfig.o\
								hal/phydm/phydm.o\
								hal/phydm/phydm_dig.o\
								hal/phydm/phydm_pathdiv.o\
								hal/phydm/phydm_rainfo.o\
								hal/phydm/phydm_dynamictxpower.o\
								hal/phydm/phydm_adaptivity.o\
								hal/phydm/phydm_cfotracking.o\
								hal/phydm/phydm_noisemonitor.o\
								hal/phydm/phydm_beamforming.o\
								hal/phydm/phydm_dfs.o\
								hal/phydm/txbf/halcomtxbf.o\
								hal/phydm/txbf/haltxbfinterface.o\
								hal/phydm/txbf/phydm_hal_txbf_api.o\
								hal/phydm/phydm_adc_sampling.o\
								hal/phydm/phydm_ccx.o\
								hal/phydm/phydm_psd.o\
								hal/phydm/phydm_primary_cca.o\
								hal/phydm/phydm_cck_pd.o\
								hal/phydm/phydm_rssi_monitor.o\
								hal/phydm/phydm_auto_dbg.o\
								hal/phydm/phydm_math_lib.o\
								hal/phydm/phydm_api.o\
								hal/phydm/phydm_pow_train.o\
								hal/phydm/phydm_lna_sat.o\
								hal/phydm/halrf/halrf.o\
								hal/phydm/halrf/halrf_debug.o\
								hal/phydm/halrf/halphyrf_ce.o\
								hal/phydm/halrf/halrf_powertracking_ce.o\
								hal/phydm/halrf/halrf_powertracking.o\
								hal/phydm/halrf/halrf_kfree.o
_PHYDM_FILES +=	hal/phydm/rtl8821c/halhwimg8821c_bb.o \
								hal/phydm/rtl8821c/halhwimg8821c_mac.o \
								hal/phydm/rtl8821c/halhwimg8821c_rf.o \
								hal/phydm/rtl8821c/phydm_hal_api8821c.o \
								hal/phydm/rtl8821c/phydm_regconfig8821c.o\
								hal/phydm/halrf/rtl8821c/halrf_8821c.o\
								hal/phydm/halrf/rtl8821c/halrf_iqk_8821c.o
8821cu-y += $(_PHYDM_FILES)


_HAL_HALMAC_FILES +=	hal/halmac/halmac_api.o
_HAL_HALMAC_FILES +=	hal/halmac/halmac_88xx/halmac_bb_rf_88xx.o \
			hal/halmac/halmac_88xx/halmac_cfg_wmac_88xx.o \
			hal/halmac/halmac_88xx/halmac_common_88xx.o \
			hal/halmac/halmac_88xx/halmac_efuse_88xx.o \
			hal/halmac/halmac_88xx/halmac_flash_88xx.o \
			hal/halmac/halmac_88xx/halmac_fw_88xx.o \
			hal/halmac/halmac_88xx/halmac_gpio_88xx.o \
			hal/halmac/halmac_88xx/halmac_init_88xx.o \
			hal/halmac/halmac_88xx/halmac_mimo_88xx.o \
			hal/halmac/halmac_88xx/halmac_pcie_88xx.o \
			hal/halmac/halmac_88xx/halmac_sdio_88xx.o \
			hal/halmac/halmac_88xx/halmac_usb_88xx.o
_HAL_HALMAC_FILES +=	hal/halmac/halmac_88xx/halmac_8821c/halmac_cfg_wmac_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_common_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_gpio_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_init_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_pcie_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_phy_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_pwr_seq_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_sdio_8821c.o \
			hal/halmac/halmac_88xx/halmac_8821c/halmac_usb_8821c.o
_HAL_INTFS_FILES :=	hal/hal_intf.o \
			hal/hal_com.o \
			hal/hal_com_phycfg.o \
			hal/hal_phy.o \
			hal/hal_dm.o \
			hal/hal_dm_acs.o \
			hal/hal_btcoex_wifionly.o \
			hal/hal_btcoex.o \
			hal/hal_mp.o \
			hal/hal_mcc.o \
			hal/hal_hci/hal_usb.o \
			hal/led/hal_led.o \
			hal/led/hal_usb_led.o
_HAL_INTFS_FILES +=	hal/hal_halmac.o
_HAL_INTFS_FILES +=	hal/rtl8821c/rtl8821c_halinit.o \
			hal/rtl8821c/rtl8821c_mac.o \
			hal/rtl8821c/rtl8821c_cmd.o \
			hal/rtl8821c/rtl8821c_phy.o \
			hal/rtl8821c/rtl8821c_dm.o \
			hal/rtl8821c/rtl8821c_ops.o \
			hal/rtl8821c/hal8821c_fw.o
_HAL_INTFS_FILES +=	hal/rtl8821c/usb/rtl8821cu_halinit.o \
			hal/rtl8821c/usb/rtl8821cu_halmac.o \
			hal/rtl8821c/usb/rtl8821cu_io.o \
			hal/rtl8821c/usb/rtl8821cu_xmit.o \
			hal/rtl8821c/usb/rtl8821cu_recv.o \
			hal/rtl8821c/usb/rtl8821cu_led.o \
			hal/rtl8821c/usb/rtl8821cu_ops.o
_HAL_INTFS_FILES +=hal/efuse/rtl8821c/HalEfuseMask8821C_USB.o
_HAL_INTFS_FILES += $(_HAL_HALMAC_FILES)
8821cu-y += $(_HAL_INTFS_FILES)


_BTC_FILES += hal/btc/halbtc8821cwifionly.o
_BTC_FILES += hal/btc/halbtc8821c1ant.o \
				hal/btc/halbtc8821c2ant.o
8821cu-y += $(_BTC_FILES)


rtk_core :=	core/rtw_cmd.o \
		core/rtw_security.o \
		core/rtw_debug.o \
		core/rtw_io.o \
		core/rtw_ioctl_query.o \
		core/rtw_ioctl_set.o \
		core/rtw_ieee80211.o \
		core/rtw_mlme.o \
		core/rtw_mlme_ext.o \
		core/rtw_mi.o \
		core/rtw_wlan_util.o \
		core/rtw_vht.o \
		core/rtw_pwrctrl.o \
		core/rtw_rf.o \
		core/rtw_recv.o \
		core/rtw_sta_mgt.o \
		core/rtw_ap.o \
		core/mesh/rtw_mesh.o \
		core/mesh/rtw_mesh_pathtbl.o \
		core/mesh/rtw_mesh_hwmp.o \
		core/rtw_xmit.o	\
		core/rtw_p2p.o \
		core/rtw_rson.o \
		core/rtw_tdls.o \
		core/rtw_br_ext.o \
		core/rtw_iol.o \
		core/rtw_sreset.o \
		core/rtw_btcoex_wifionly.o \
		core/rtw_btcoex.o \
		core/rtw_beamforming.o \
		core/rtw_odm.o \
		core/rtw_rm.o \
		core/rtw_rm_fsm.o \
		core/efuse/rtw_efuse.o
8821cu-y += $(rtk_core)
