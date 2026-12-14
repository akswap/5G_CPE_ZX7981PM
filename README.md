# 5G_CPE_ZX7981PM

Firmware, setup guides, and modem profile notes for the **ZX7981PM 5G CPE**, tested in India.

## Router and modem

| Item | Details |
| --- | --- |
| Router model | **ZX7981PM** |
| Router platform | MediaTek MT7981, ARMv8 |
| Router firmware | 9.9.3, based on OpenWrt 21.02-SNAPSHOT |
| Cellular modem | **Quectel RG501Q-EU** |
| Tested modem firmware | `RG501QEUAAR12A11M4G_04.301.04.301` |
| Carrier profile | Commercial-Reliance MBN for the RG501Q-EU in India |

The sysupgrade images in this repository are for the **ZX7981PM**. The modem firmware revision and MBN profile are separate from the router firmware version.

## Latest firmware

**ZX7981PM 9.9.3 with automatic 464XLAT** is available through the router's WebUI firmware upgrade. Choose **Keep Settings** to retain your configuration and apply the included migration.

[Download the sysupgrade .bin](https://github.com/akswap/5G_CPE_ZX7981PM/releases/download/v9.9.3-trackip-wan6/ZX7981PM-9.9.3-Final-Auto464XLAT-sysupgrade.bin) · [Release page](https://github.com/akswap/5G_CPE_ZX7981PM/releases/tag/v9.9.3-trackip-wan6)

SHA-256 `17a04c619875de9daca198ba504d531403d4695a6211e6cbb843cc635e4b353c`

### Firmware updates

- **Automatic 464XLAT.** When the cellular modem supplies usable IPv4, the router skips the extra CLAT tunnel. When the cellular connection is IPv6-only and NAT64 is available, CLAT starts automatically and provides a fallback for IPv4 traffic.
- **Wired WAN.** The wired 464XLAT retry loop is disabled. WAN Priority and Load Balance can use wired IPv6 when the upstream router forwards IPv6. With an IPv4-only upstream, wired IPv4 remains available alongside cellular IPv6.
- **Network Load settings.** Saved IPv4 Track IPs persist after refreshing the page.
- **Home dashboard.** The connection diagram shows combined WAN and cellular download and upload rates. Separate rates update every 1.5 seconds. The dashboard also shows live CPU usage and the active uplink.
- **LAN SSH** is enabled.

The PM WebUI validator accepted this build. After flashing and rebooting, the router skipped CLAT while the Jio modem supplied IPv4, and IPv4 and IPv6 both showed a 50:50 WAN and Jio policy. Test IPv4 connections used both links. In a separate test of the live fix, CLAT came up automatically when the modem's IPv4 interface was paused, carried IPv4 downloads and stopped when the modem's IPv4 returned.

## Setup guides

- [Enable LAN SSH without flashing](docs/Enable-LAN-SSH-Without-Flashing.md)
- [Earlier LAN SSH firmware and Commercial-Reliance MBN for India](https://github.com/akswap/5G_CPE_ZX7981PM/releases/tag/ZX7981PM-9.9.3-SSH-IndiaZX7981PM-9.9.3-SSH-India)
