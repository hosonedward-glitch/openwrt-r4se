# OpenWrt for NanoPi R4SE

Unofficial OpenWrt port for the FriendlyElec NanoPi R4SE,
with eMMC support adapted from ImmortalWrt.

基于 OpenWrt 官方发行版本，为 NanoPi R4SE
移植 eMMC 支持的非官方固件项目。

## Firmware Information / 固件信息

| Item | Value |
| --- | --- |
| Device | FriendlyElec NanoPi R4SE |
| SoC | Rockchip RK3399 |
| Architecture | ARM64 |
| Target | rockchip/armv8 |
| OpenWrt | 25.12.7 |
| Linux kernel | 6.12.122 |
| Branch | r4se-port |
| Port commit | 5ecfd9f |
| Reported revision | r33553-be3d18fc70 |
| Build date | 2026-12-27 |

## Features / 主要功能

- NanoPi R4SE board support
- eMMC boot and storage support
- U-Boot board configuration
- Linux device tree support
- Ethernet interface and LED configuration
- ext4 and squashfs firmware images
- LuCI web management interface

## Porting Changes / 移植修改

The initial port modifies nine files in OpenWrt,
with 148 insertions and one deletion.

The changes include:

- U-Boot device tree and defconfig
- Linux kernel device tree
- Rockchip firmware image definition
- Network interface configuration
- LED configuration
- Network interrupt affinity configuration

## Kernel Information / 内核信息

Kernel version: 6.12.122

Kernel ABI hash of the released build:

    4efc194b1e2204eb1f0d7a0bab8995dc

The firmware reports an upstream-style revision.
This is a locally modified build, not an official
unmodified OpenWrt image.

Kernel module compatibility must be verified before
installing packages from upstream repositories.

## Build Information / 编译信息

The configuration and feed revisions of the successful
build are preserved in:

    r4se-build/25.12.7/

Files:

- config.buildinfo
- feeds.buildinfo
- version.buildinfo
- sha256sums

These files record the successful build configuration.
Exact reproduction of the binary images has not yet
been independently verified.

## Downloads / 固件下载

Firmware images are available on the Releases page:

https://github.com/hosonedward-glitch/openwrt-r4se/releases

Always verify SHA256 checksums before flashing.
Back up existing configuration and storage data first.

Only use these images on the intended NanoPi R4SE device.
Automatic upgrades from upstream should not be used
without confirming device and image compatibility.

## Credits / 致谢

- OpenWrt Project
  https://github.com/openwrt/openwrt

- ImmortalWrt Project
  https://github.com/immortalwrt/immortalwrt

- FriendlyElec
  https://www.friendlyelec.com/

## License / 许可证

The original upstream licensing and copyright notices
are preserved.

See the original OpenWrt documentation:
[README.upstream.md](README.upstream.md)

## Maintainer / 维护者

Edward (hosonedward-glitch)
