# G7615AV5 Hyfy 固件构建（ZWRT 开源基线）

面向 **ZTE ZXHN G7615AV5（ZX279133，FTTR 主网关，vid=104）** 的 `immortalwrt-Hyfy` 定制固件。基线为开源 ZWRT（`fxfall/ZWRT@next`，固定 commit `13e8d55d`），通过 GitHub Actions 云端编译，每次产出主机（`-master`）与从机（`-slave`）两份 `squashfs-sysupgrade.bin`，首次刷写使用设备 `middle` 分区内的 **ZX133 BootWeb** 恢复台。

## 为什么不是 QWRT 源码

当前设备运行的是 QWRT `R26.12.26`（OpenWrt 25.12.6，Linux 7.3.11，`arch_mode=zwrt_hybrid`），但 QWRT 没有公开的完整源码仓库；社区常说的 QWRT 是闭源固件/付费 SDK 路线。ZWRT 是公开的 GPL-2.0 项目，`next` 分支原生支持 `zte_g7615av5`（README 标记 🟢 已验证），因此 Hyfy G7615AV5 以 ZWRT 为基线。

## 从 HX5-FM1Pro 移植的内容

- `immortalwrt-Hyfy` 固件命名、主机名、时区/NTP、zram `lzo-rle` 首启默认值。
- 猫点饭 MaoFan 主题/仪表盘（同一 feed 与固定 commit）。
- 首启随机 WPA2 密钥（`Hyfy` / `Hyfy_5G`），写入 `/etc/hyfy-wifi-psk` 与 SSH banner；不再使用固定默认密码。
- ZMesh 的两项关键修复：
  - `sync-local-wifi.uc` 只在 `ieee80211k/v=1` 时写入 `bss_transition`/`wnm_sleep_mode`，否则删除，避免 mt76 无线掉线；
  - `zmeshd.init` 启动前最多等待 25 秒让 `br-lan` UP，并增加 `lan` interface trigger；配合 `/etc/hotplug.d/iface/95-zmesh-l2-recover` 在 `l2_active=false` 时自动重启一次。
- PassWall（Xray + SingBox 核心）、Samba 4.22.7（ZWRT 上游 feed 自带 `005-musl_uintptr.patch` 修复 cmocka `uintptr_t` 冲突，无需重复注入 HX5 的 999 补丁）、USB 自动挂载/共享、Diskman、ttyd、htop/nano/tcpdump/bash/curl。
- 沿用 vhu231/ZWRT-Mod 的 G7615AV5 硬件修正：CPU OPP（关闭 1400MHz，1100–1300MHz 仅 turbo）、Wi-Fi 1.8V/3.3V/1.0V 供电 GPIO hog、5G 天线开关 GPIO、ZX279201 GPIO 初始化。

## 未移植的 HX5-FM1Pro 内容

- HX5 的 DTS/GPIO/LED 映射、`zx279132-xpon` 的 PON LED activate 补丁、USB3 retrain 控制器地址：与 ZX279133 平台无关。
- HX5 的 ZMesh 固定 commit：ZWRT 自带更新版 `zmesh`，仅在源码上打上述两项补丁。
- `dummy0` 测试接口：不属于 G7615AV5 必需功能。

## BootWeb 与分区

- DTS 把 `0x1700000` 的 OEM kernel1 槽标记为只读 `oem-kernel`，不再暴露 `kernel` MTD；BootWeb 位于 `middle`（只读保留）。
- 当前设备 UBI 已含 `ubi0:kernel`、`ubi0:rootfs`、`ubi0:rootfs_data`（BootWeb 统一 UBI 布局）。首次刷写进入 BootWeb 后上传本固件 `sysupgrade.bin`，由 BootWeb 重建统一 UBI。
- 之后的 LuCI/SSH `sysupgrade` 走 `platform.sh` 的 pure-UBI 分支，写入 UBI 卷，不碰 `middle` 与 `oem-kernel`，BootWeb 保留。

### 首次刷机（从当前 QWRT 切到 Hyfy）

> **不要在当前 QWRT 里直接 sysupgrade。** QWRT 的 `platform.sh` 因 `mtd6` 仍叫 `kernel`，会走 kernel+ubi 分支把 FIT 写进裸 `mtd6`，而 BootWeb 是从 `ubi0:kernel` 卷启动的，写错位置会无法启动。必须用 BootWeb 网页恢复台刷入。

1. **先备份**（强烈建议）：记录 `cat /proc/mtd`，逐分区保存
   `dd if=/dev/mtdN of=/tmp/mtdN.bin`（N=0…7），拷回电脑；或进 BootWeb 用 `/api/backup?mtd=N` 下载。至少保住 `mtd0`–`mtd5`（含 `middle` 里的 BootWeb 本体）。
2. 电脑网卡设静态 IP `192.168.1.100/255.255.255.0`，网线插 G7615AV5 的 **LAN2/LAN3/LAN4**（`lan1` 是 WAN 口，不要插）。
3. 断电重上电，**3 秒内**按住机身 `Reset`（或 `WiFi`/`LED` 键）进入 BootWeb；若按键无效，用 TTL 串口进 `ZX133 BootWeb`。
4. 浏览器打开 `http://192.168.1.1/`，进入 BootWeb 恢复台。
5. 选择本固件 `immortalwrt-Hyfy-*-zte_g7615av5-{master,slave}-squashfs-sysupgrade.bin` 上传（见下节「两份固件」），BootWeb 会合成统一 UBI（`kernel`/`rootfs`/`rootfs_data` 卷）后自动重启。
6. 重启后按下面「首启后」连入。**BootWeb 不会被覆盖**，以后刷坏仍可用同样方式救回。

## 两份固件：主机（master）/ 从机（slave）

同一次构建产出两份 sysupgrade 镜像，内核、驱动、软件包完全相同，**唯一区别是首次启动（uci-defaults）写入的默认配置**；两份都已刷过机以后再切换角色，只需在 LuCI 里改对应配置或重刷另一份。

| 文件名 | 角色 | 首启默认 |
| --- | --- | --- |
| `…-zte_g7615av5-master-squashfs-sysupgrade.bin` | 主机 / 独立网关 | 主机名 `G7615AV5`；`board.d` 自动把 `lan1-4`(+`fttr0`) 归 LAN、其余作 WAN；`zmesh.global` `role=controller` `enabled=1` `onboard_state=configured` `backhaul_policy=wired` `smart_connect=0`；`zmeshd` 启用、`zmesh-agent` 停用；`zte_fttr.global.enabled=0`；`pon.main.fttr_slave=0`；Wi-Fi `Hyfy`/`Hyfy_5G` WPA2-PSK 随机密钥；开 DHCP。 |
| `…-zte_g7615av5-slave-squashfs-sysupgrade.bin` | 从机（接在 G7716V6 等主猫 FTTR 光纤后） | 主机名 `G7615AV5-1F`；`lan` 静态 `192.168.2.6/24`、`multipath=off`；`br-lan` 含 `lan1-4`+`fttr0`+`pon`，无 `wan` 接口；关闭 `dhcp.lan`/`odhcpd`/IPv6 RA，无 `ula_prefix`；`fttr_mgmtdn`（`fttr0.4000`，`172.31.254.1/24`）+ 对应 DHCP；`pon.main.fttr_slave=1`；`zte_fttr.global.enabled=1` `auto_bridge=1` `bridge_interface=lan` `hairpin=1` `hw_upstream=1` `onu_optical_fix=1` `dba_mode=static`、`mgmt` VLAN 4000 `172.31.254.1`；`zmesh.global` `role=agent` `enabled=0` `fttr_slave=1` `fttr_cascade=0` `auto_adopt_fttr=0` `mobility_domain=5878`；`zmeshd` 停用、`zmesh-agent` 启用；Wi-Fi `Hyfy`/`Hyfy_5G` **SAE-mixed**（WPA2/WPA3 混合）+ `mobility_domain=5878` + 802.11k/v，随机密钥同主机版方案。 |

从机镜像对应的是现网这台 G7615AV5（接在 G7716V6 的 FTTR 下、已走「路线 B」：`role=agent`、`zmesh-agent`、无 `zmeshd`、关闭 IPv6 ULA/odhcpd）的**验证通过状态**，但它是**出厂态首启自动生成**，不含现网的既有配置（PPPoE、PassWall 节点、Samba 口令、ZMesh 配对关系等）——升级/重刷前请做好 `/etc/config` 备份。
从机镜像请只用于从机角色：它没有 WAN，不能直接拨号；插网线到主猫 LAN 与 FTTR 光纤同时存在时按现网拓扑接线（`lan1-4` 与主猫同网段）。

## 移植自 PonWrt/immortalwrt G7615AV5 镜像的服务

参考别人编的 `immortalwrt-zx279133-generic-zte_g7615av5-bootweb-squashfs-sysupgrade.bin`，在固定 feed 内可用的服务已加入两份镜像：

- 主题：`luci-theme-argon`（与 MaoFan 并存，可在 LuCI 切换）
- 多 WAN：`mwan3` + `luci-app-mwan3`（中文）
- 策略路由：`pbr` + `luci-app-pbr`（中文）
- UPnP IGD：`luci-app-upnp`（中文，nftables 版 miniupnpd 自动依赖）
- 网络唤醒：`luci-app-wol`（中文）+ `etherwake`

**iStore 未内置**：别人镜像里的 iStore 是 24.10 的 Lua-LuCI 版（`luci-app-store` + `luci-compat`），而本构建线（ZWRT `13e8d55` / `fxfall/luci@f912581`）是 25.12 的纯 ucode LuCI，固定 feed 里没有 `luci-compat`/`luci-app-store`，直接编入会缺依赖起不来；如需 iStore 需要单独做 ucode 版移植（工作量大），或改用 LuCI 自带软件包/自行配置 opkg 源。他人镜像中的 `honk`/`fluent`/`portweaver`/`ustpd`/`vlmcsd`/`autoreboot`/`zx279133-smp` 以及 `xpon/omci/oam` 光栈均为其自研或与 ZWRT 的 `pon.main`+`zte-pond` 栈冲突，未纳入。

## 构建

```bash
bash build-g7615av5.sh /path/to/empty-linux-build-dir
```

脚本先全量构建 `master`，随后把 `g7615av5/slave-rootfs/` 覆盖到 `files/` 再执行一次 `make`（只重打 rootfs/镜像，不重编软件包）产出 `slave`，并断言两份镜像不同；工作流另把两份镜像与 `g7615av5-sha256.txt` 挂到 Release（tag `g7615av5-hyfy-run<run>`）以便免 token 下载。GitHub Actions：手动运行或推送命中路径触发 `G7615AV5 Hyfy Builder`，产物 artifact 名为 `immortalwrt-Hyfy-G7615AV5-<run>`。

## 首启后

- 默认 Wi-Fi：`Hyfy` / `Hyfy_5G`，密钥在 `/etc/hyfy-wifi-psk`，SSH 登录 banner 也会显示。
- 主机镜像 Wi-Fi 为 WPA2-PSK（`psk2`），从机镜像为 SAE-mixed（与现网主猫 `sae-mixed` + `mobility_domain 5878` 匹配）。
- 默认管理员：`root`，首次登录请立即设置密码（若从旧固件保留配置升级，则沿用旧密码）。
- 主机镜像 Mesh 默认 `controller` + 有线回程（`backhaul_policy=wired`），使用 ZMesh（`zmeshd`）；从机镜像为 `agent`，由主猫 `auto_adopt_fttr=0` 下按 `zmesh-agent` 配对接入。CA1 等子路由需重新配对；如只需保留原配置，请勿在刷机时勾选清除或覆盖配置。
