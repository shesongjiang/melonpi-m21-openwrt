# MelonPi M21 — ImmortalWrt 板级支持与固件

面向 **MelonPi M21**（MediaTek MT7621，16 MiB SPI NOR，无无线、无 PCIe）的 ImmortalWrt 板级支持、可复现构建脚本与预编译固件。

- 目标平台：`ramips/mt7621`
- profile：`DEVICE_melonpi-m21`（单 profile，不使用 16M/32M 双档命名）
- 设备树 compatible：`melonpi,m21`
- 已验证源码基线：ImmortalWrt master `c4c69cfede1bd4a28fa01b9079a7eb61ef4fed4a`
- **源码仓库（推荐，clone 后无需打补丁）**：<https://github.com/shesongjiang/immortalwrt/tree/melonpi-m21>
- 本仓库定位：固件 release、桌面交付包、`build.sh` 一键构建脚本与历史补丁；源码内容以 fork 分支为准。

## 硬件规格

| 项目 | 规格 |
|---|---|
| SoC | MediaTek MT7621，880 MHz，4 线程（2C2T） |
| 内存 | 256 MiB DDR（由 bootloader 传递，DTS 不定义 memory 节点） |
| Flash | 16 MiB SPI NOR |
| 分区 | u-boot `0x0-0x30000`（192K）；u-boot-env `0x30000-0x40000`（64K）；factory `0x40000-0x50000`（64K）；firmware `0x50000-0x1000000`（16064K） |
| 有线 | 1× WAN（gmac1）+ 1× LAN（MT7530 switch port 1） |
| USB | USB 3.0（xhci，DFT 默认路径未改动） |
| 存储卡 | microSD（sdhci，1-bit 总线，50 MHz high-speed；CD 接 MT7621 G3/ND_CLE，SDXC 原生检测） |
| 无线 | 无（pcie0/1/2 均无卡，无 802.11 设备） |
| PCIe | 无。DTS 用 `/delete-node/` 删除 PCIe 控制器、两个 PHY 及 pcie pinctrl |
| LED | GPIO0 = `green:sys`，高电平有效；GPIO16 = `blue:power`，高电平有效 |
| 按键 | GPIO13 = `user`（EV_SW），低电平有效；GPIO18 = `reset`，低电平有效 |
| 串口 | UART0，`console=ttyS0,115200` |

## 仓库结构

```
board/
  mt7621_melonpi-m21.dts               # 单 profile 板级 DTS
  mt7621.mk                            # ImmortalWrt 修改后的完整 image 定义
  02_network                           # 修改后的 board.d 网络脚本
  platform.sh                          # 修改后的 sysupgrade 脚本
  0001-ramips-add-melonpi-m21-support.patch  # 带 commit message 的完整补丁（可 git apply / git am）
  0002-melonpi-m21-defaults.patch      # 默认 LAN 192.168.66.1 / DHCP 100-200 / 通用自动挂载
  0003-melonpi-m21-stable-mac.patch    # LAN/WAN MAC 稳定性修复（SPI NOR UID + uci-defaults）
  melonpi-m21-board.patch              # 纯 diff（不含邮件头）
  melonpi-m21.patch                    # 参考：qooke/openwrt 原始 16M/32M 双档补丁
packages/
  luci-theme-cpe/                      # CPE 主题（原样拷贝）
  luci-app-cpe-panel/                  # CPE 面板（原样拷贝）
config/
  final.config                         # 本次验证过的最终 .config
  feeds.conf                           # 五个官方 feed + qmodem
  config-diff-vs-reference.txt         # 与参考 16M 配置的完整 diff
  CONFIG-NOTES.md                      # 配置差异与原因说明
build.sh                               # 从零构建脚本（固定 ImmortalWrt 与 QModem 版本）
.github/workflows/build.yml            # GitHub Actions：构建并上传 artifact / release
LICENSE                                # GPL-2.0-only
```

### 完整复现说明

首选方式是直接 clone fork 的 `melonpi-m21` 分支（见「构建 0」）。本仓库同时以「补丁 + 文件拷贝」形式保留同一套改动，用于复现历史版本、向上游提交或校验 fork：

| 改动 | 来源 | 由谁应用 |
|---|---|---|
| 板级 DTS `target/linux/ramips/dts/mt7621_melonpi-m21.dts` | 补丁 `board/0001` | `build.sh` |
| image 定义 `target/linux/ramips/image/mt7621.mk`（`Device/melonpi-m21`、`IMAGE_SIZE 16064k`、`SUPPORTED_DEVICES`、`BOARD_NAME`） | 补丁 `board/0001` | `build.sh` |
| `target/linux/ramips/mt7621/base-files/etc/board.d/02_network`（lan/wan 与默认 LAN 192.168.66.1） | 补丁 `board/0001` + `board/0002` | `build.sh` |
| `target/linux/ramips/mt7621/base-files/lib/upgrade/platform.sh` | 补丁 `board/0001` | `build.sh` |
| 默认 `etc/config/fstab`（anon_mount）与 `etc/uci-defaults/95-melonpi-dhcp`（DHCP 100–200） | 补丁 `board/0002` | `build.sh` |
| LAN/WAN MAC 稳定性：`etc/uci-defaults/96-melonpi-mac` + `patches-6.18/400-spi-nor-read-unique-id.patch` | 补丁 `board/0003` | `build.sh` |
| LuCI 主题 `package/luci-theme-cpe` | `packages/luci-theme-cpe` | `build.sh` 拷贝 |
| CPE 面板 `package/luci-app-cpe-panel`（前后端、rpcd、菜单、翻译） | `packages/luci-app-cpe-panel` | `build.sh` 拷贝 |
| `.config` | `config/final.config` | `build.sh` 拷贝后 `make defconfig` |
| feeds（含 QModem 固定 commit） | `config/feeds.conf` | `build.sh` |

**已验证**：在临时目录从 `c4c69cfede` 干净检出，仅按 `build.sh` 的方式应用 `0001`、`0002`、`0003` 并拷贝 `packages/` 与 `config/` 后，上述文件与本地验证过的工作树逐文件 `cmp` 一致；三个补丁均可对上游该 commit 按 0001→0002→0003 顺序干净 `git apply`。仓库中未包含任何口令、密钥或个人路径。

## 构建

### 0. 源码仓库（推荐，无需打补丁）

所有源码改动（板级 DTS、`mt7621.mk`、`luci-theme-cpe`、`luci-app-cpe-panel`、默认配置等）已以普通提交形式放在 ImmortalWrt fork 的 `melonpi-m21` 分支，保留完整提交历史：

**<https://github.com/shesongjiang/immortalwrt/tree/melonpi-m21>**

```bash
git clone -b melonpi-m21 https://github.com/shesongjiang/immortalwrt.git
cd immortalwrt
cp melonpi-m21.feeds.conf feeds.conf
./scripts/feeds update -a
git -C feeds/qmodem fetch --unshallow
git -C feeds/qmodem checkout --detach d28f330ee40ab5cc866e491e925a2e9e230c001a
./scripts/feeds install -a
cp melonpi-m21.defconfig .config
make defconfig
make -j"$(nproc)"
```

该分支保留上游 ImmortalWrt 的 README/LICENSE 与版权署名（GPL-2.0），本板新增代码同为 GPL-2.0-only。

> 本仓库与 fork 内容可能重复时，**以 fork 分支源码为准**；下面的 `build.sh` + 补丁方式用于复现历史版本与向上游提交。

### 1. 安装依赖（Debian/Ubuntu，需要 sudo）

```bash
sudo apt-get update
sudo apt-get install -y build-essential clang flex bison g++ gawk \
  gcc-multilib g++-multilib gettext git libncurses-dev libssl-dev \
  python3 python3-pyelftools rsync swig unzip zlib1g-dev libelf-dev texinfo
```

### 2. 一键构建

```bash
git clone <本仓库地址> melonpi-m21-openwrt
cd melonpi-m21-openwrt
./build.sh                  # 默认 nproc 并发、工作目录 ~/melonpi-m21-build
# 可选：JOBS=16 WORK_DIR=/data/build ./build.sh
```

脚本会严格按以下顺序执行，任一步失败立即退出：

1. `git clone` ImmortalWrt 并检出固定 commit `c4c69cfe`；
2. `git apply` 板级补丁（`0001` → `0002` → `0003`），并校验 `Device/melonpi-m21`、`IMAGE_SIZE := 16064k`、DTS 与 MAC 兜底脚本存在；
3. 写入 `feeds.conf`，`feeds update -a`，将 `feeds/qmodem` 固定到 `d28f330e` 后重建索引、`feeds install -a`；
4. 复制 `luci-theme-cpe`、`luci-app-cpe-panel` 到 `package/`；
5. 应用 `config/final.config`，`make defconfig`，校验 profile、关键包（含 USB 存储相关 kmod）与 board 元数据变量，拒绝 wpad/hostapd；
6. `make -j$(nproc)`；
7. 校验镜像存在、大小 ≤ 16,449,536 字节（16064 KiB），检查 manifest 不含无线包，输出 SHA-256。

产物位于 `~/melonpi-m21-build/immortalwrt/bin/targets/ramips/mt7621/`。

## 预编译固件

最新版本：`v1.8.8-20261225`（华为随行 WiFi X USB 上行 + mwan3 上行注册/NAT 修复 + 内核 flock 互斥 + 蜂窝卡片型号/参数）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `immortalwrt-ramips-mt7621-melonpi-m21-squashfs-sysupgrade.bin` | 16,056,860 字节（约 15.31 MiB） | `148ce14aa9124225f963f08aa6746dba61bc1dce7798182811479d2446d1b7a9` |

- 镜像上限：rootfs_data 起点 `0xF90000` = 16,318,464 字节，本镜像余量 261,604 字节（约 255.5 KiB）
- 内核：`6.18.60~cbfbdaf4542642d3afbc7d77f8147cb0-r1`（与 v1.1.0–v1.6.3 相同；`400-spi-nor-read-unique-id.patch` 为内核源码补丁，不改变内核包版本字符串）
- metadata：`new_supported_devices = ["melonpi,m21"]`、`board = "melonpi,m21"`，设备上 `sysupgrade -T` 可通过
- 镜像内含：`luci-theme-cpe`、`luci-app-cpe-panel`、`mwan3`、`qmodem` + `luci-app-qmodem-next`、`kmod-qmi_wwan_f/q/s`、`kmod-mmc-mtk`、`kmod-usb3`；不含 wpad/hostapd/kmod-mt76/kmod-mac80211
- USB 存储：`kmod-usb-storage`、`kmod-usb-storage-uas`、`kmod-scsi-core`、`kmod-fs-vfat`、`kmod-fs-exfat`、`kmod-nls-cp437`（依赖 `kmod-nls-iso8859-1`），支持 **FAT32 / exFAT / ext4**，**NTFS 不支持**
- TF 卡：`kmod-mmc-mtk` 驱动，1-bit 总线；CD 接 MT7621 G3（ND_CLE / GPIO43，SD 模式下为 SD_CD），FAT32 读写实测通过（1-bit 50 MHz 顺序读写约 5.3 / 5.7 MB/s）
- 默认 LAN：`192.168.22.1/24`，DHCP 池 `192.168.22.100–200`

### 本版变更（v1.8.8，含 v1.8.3–v1.8.7 的修复）

- **USB 上行拿到 DHCP 但 LAN 上不了网（根因修复）**：mwan3 默认规则所用策略在没有在线成员时会把转发流量打上 `0x3e00` 标记，随即命中 `ip rule ... fwmark 0x3e00/0x3f00 unreachable`。`melonpi-usbwan` 现在把 `WANusb` / `2_1` 及其成员注册进 `default_rule_v4` / `default_rule_v6` 引用的策略（只动默认规则用到的策略），并把 `WANusb` / `2_1` / `2_1v6` 加入 wan 防火墙 zone；`fw4` 是一次性脚本，改为调用 `/etc/init.d/firewall reload`。
- **互斥改用内核 `flock`**：`melonpi-usbwan` / `melonpi-usbport` 删除自研文件锁与 meta 锁（其 stale 回收存在 TOCTOU），改为 `exec 9>>锁文件` + `flock -x -n 9` 重试；进程被 kill / OOM / 掉电时由内核释放，抢不到锁的事件写入 pending 由持锁者退出时补跑；持锁期间派生的后台子进程显式关闭锁 fd。
- **用户自建配置只尊重不改写**：`network.2_1` 没有 `melonpi_shell=1` 时只记日志；`ensure_mwan3` 清理反 family 成员前加了 ownership 判断，不会删掉用户自建的 `WANusb6` 成员。
- **`melonpi-usbport`**：控制器 `bind` 连续失败后，由持有 `$REBOUND.retry` flock 的后台子进程延迟重试（最多 5 次 × 20 s）；`rebind_once` 入口用 flock 试探，避免控制器未绑定期间重复 unbind。
- **面板**：蜂窝卡片型号行固定显示「华为随身WiFi X」、厂商 HUAWEI，并展示设备自报的型号/硬件/固件/IMEI/ICCID/制式/信号/网关；`cellular` 数据异常时仍走华为兜底，取不到的字段留空。
- **现场验证**：用户现场确认华为随行 WiFi X 上行正常。
- **台架验证（本版镜像，保留配置 sysupgrade）**：正常启动、`/overlay` 与 `/tmp` 正常、`dmesg` 无 oops/BUG/Call Trace、`br-lan 192.168.22.1/24`、ping 通、LuCI 首页返回 403（未登录的正常拒绝）、`ubus call cpe_network status` 返回合法 JSON。台架无 USB 模组在位，故 USB 识别/DHCP/mwan3 上线与蜂窝卡片实机显示以现场验证为准。

### 本版变更（v1.8.2）

- **华为随行 WiFi X（USB `12d1:*`，HiLink CDC/RNDIS 网络共享）上行**：板级 `melonpi-usbwan` 新增独立分支，按实际网卡名建立/校正 `network.WANusb`（`dhcp`、`metric=20`、`defaultroute=1`、标记 `melonpi_huawei=1`），并加入 wan zone；**不做任何 AT/串口/QMI/模式切换探测**，也不依赖 qmodem；通信壳 `2_1/2_1v6` 与 qmodem（RM500U）路径不变。
- **容忍设备自身周期复位**：现场串口观测到该设备约每 39.5 s 重枚举一次（zero-CD / cdc_ether / rndis_host 轮换）。上行脚本要求网卡名连续采样一致才动手、`network reload` 限速 30 s、接口已 up 不再 ifup、设备整体消失 90 s 后才延迟清理。
- **xHCI USB2 端口 Compliance Mode 恢复**：新增 `usr/sbin/melonpi-usbport`、`etc/hotplug.d/usb/20-melonpi-usbport`、`etc/init.d/melonpi-usbport`（`S95`）。对没有子设备的端口尝试 VBUS 复位；本板无 per-port 电源开关时回退 `xhci-mtk` unbind/bind 10 秒（每启动一次、每次启动最多主动 5 次），对应《USB 诊断报告-华为随行WiFiX》中的端口卡死根因。
- **面板蜂窝卡片**：华为分支型号固定「华为随身WiFi X」、制造商 `HUAWEI`；附加「设备型号 / 硬件版本 / 固件版本 / IMEI / ICCID / 信噪比 / 上游网关 / USB 标识」，参数取自设备自带的 HiLink HTTP 接口，取不到留空；qmodem 循环显式跳过 `12d1`，避免与 RM500U 路径混淆；修正通信壳 rsrp 换算（原 −101.29 会被算成 −1.01）。
- **验收**：
  - 已实测（v1.8.1 → v1.8.2，保留配置 `sysupgrade` 两次）：正常进入系统；`br-lan` = 192.168.22.1/24；PC 取得 22 段租约；LuCI 静态资源与首页 HTTP 200；`ubus call cpe_network status` 返回正常 JSON；`dmesg` 无 oops/BUG/Call Trace；`logread` 出现 `melonpi-usbport: no per-port power switch, use controller rebind if needed`（开机钩子生效）。
  - **未实机验证**：华为随行 WiFi X 路径（桩测试通过：型号/运营商/制式/频段/RSRP/SINR/SIM/IMEI/网关，含无网关、API 无响应、无 SIM、qmodem 干扰等分支；**现场无该设备，未做真机拔插与上网验证**）；通信壳与 RM500U（现场均无设备）。

### 本版变更（v1.7.1，含 v1.7.0）

- **通信壳 USB 上行（Unisoc UDX710，USB `1782:4038` RNDIS）**：板级 `usr/sbin/melonpi-usbwan` 反查网卡所属 USB VID:PID，仅在壳在位且 `network.2_1` 不存在时建立 `2_1`（`proto=dhcp`、`device=usb0`、`metric=11`、`defaultroute=1`，标记 `melonpi_shell=1`）与 `2_1v6`（`dhcpv6`、`@2_1`、`extendprefix=1`），并加入 wan 防火墙 zone；壳拔出时只删自己建的段。已由 qmodem 接管的设备（RM500U）一律不动。入口：`etc/uci-defaults/97-melonpi-usbwan`（首启）与 `etc/hotplug.d/net/97-melonpi-usbwan`（插拔）。
- **overlay 首启自愈**：`lib/preinit/79_melonpi_overlay_heal` 在 `mount_root` 前只读试挂 `/dev/mtdblockN`（jffs2）。仅在“存在 rootfs_data 且 ≥64 KiB、前 64 字节非全 `0xFF`、只读挂载失败且错误不是内核不支持”三个条件同时成立时 `mtd erase` 并重启一次；健康/空白分区不动作，擦除后条件不再成立，不会循环。
- **镜像体积收敛**：`CONFIG_TARGET_SQUASHFS_BLOCK_SIZE` 由 256 改为 1024 KiB，镜像 16,319,004 → 15,925,788 字节，低于 `0xF90000` 并留 383.5 KiB 余量，未删减任何功能包。
- **默认 LAN 改为 `192.168.22.1/24`**：避开通信壳 RNDIS 的 `192.168.66.0/24` 管理网段。
- **壳状态显示修正（v1.7.1）**：壳 HTTP 在线但内部 ofono 异常时，`/api/sim`、`/api/network` 返回 `{"status":"error"}`，旧逻辑误报为“未插卡 / 未连接”。现在 `cpe_network` 区分 `READY/ABSENT/UNKNOWN` 与 `connected/disconnected/unknown`，新增 `cellular.gateway`；面板壳模式显示「通信壳在线」并在蜂窝卡片底部提供「打开通信壳后台」入口。qmodem/RM500U 路径未改。
- **实机验收**：
  - 壳 API（整板断电冷启动后）：`/api/sim` `present=true`、ICCID `898600a71724`、IMSI `460022724461254`、号码 `+8615272510364`；`/api/network` `CMCC`、`registered`、`NR 5G only`；`/api/cells` `nr`/`n28`/`rsrp -101.29 dBm`；`/api/connectivity` IPv4 53.1 ms、IPv6 49.3 ms 均成功。
  - `ubus call cpe_network status`：`sim_status=READY`、`operator=CMCC`、`connection=connected`、`radio="NR 5G (n28)"`、`gateway=192.168.66.1`、`interfaces.2_1.internet=true`。
  - 面板：上行卡片「调制解调器 / 2_1 / 活动路径」；蜂窝卡片「已连接互联网」、型号 `通信壳`、`CMCC`、`READY`、`NR 5G (n28)`；底部「打开通信壳后台」→ `http://192.168.66.1/`。
  - 回归：`/overlay` = `/dev/mtdblock6`（512 KiB jffs2）；`sysupgrade -n` 后 `2_1`/`2_1v6` 自动重建、默认路由恢复；`dmesg` 无新增 oops；root 密码保持镜像默认空。
- **PC 访问壳后台**：`2_1`/`2_1v6` 已在 wan zone，lan→wan forward 放行 + masq，无需额外规则；PC 端如另有默认路由抢占，需加 `route add 192.168.66.0 mask 255.255.255.0 192.168.22.1`。

### 本版变更（v1.6.3）

- **LAN/WAN MAC 稳定性修复**：本板 `factory`（mtd2）与 `u-boot-env`（mtd1）全为 `0xFF`，DTS `nvmem-cells` 读到无效值后 `mtk_soc_eth` 每次启动随机生成 MAC，导致 PC 的 ARP/DHCP 续租失配（169.254、ping 不通）。
- 内核补丁 `400-spi-nor-read-unique-id.patch`：经 SPI MEM 下发 `0x4B`（Read Unique ID，4 dummy bytes），在 `/sys/bus/spi/devices/spi0.0/spi-nor/uid` 暴露 8 字节 UID（本板 `e4696c3417401123`）。
- `uci-defaults/96-melonpi-mac`：factory `0xe000`/`0xe006` 有效则直接使用；否则用 `sha256(<UID>-lan)` / `sha256(<UID>-wan)` 派生本地管理 MAC（首字节 `(x & 0xfc) | 0x02`），写入 `lan`/`br-lan`/`wan` device 与 interface；UID 不可读时回退持久化 seed。
- 派生机型结果：UID `e4696c3417401123` → LAN `9e:a9:3d:70:5c:a5`、WAN `c6:21:5a:d0:25:53`。
- 实机验收：COM25 断电冷启动 3 次，`br-lan`/`lan`/`wan` MAC 与 UID 完全不变；每次 PC 均取得 `192.168.66.146`、`ping 192.168.66.1` 3/3、dnsmasq 记录 DHCPACK；TF 卡与 USB 识别、`dmesg` 无新增错误。
- 回归：TF 卡 1-bit / 50 MHz、CD 硬件检测、自动挂载与 v1.6.2 一致。

### v1.6.2 变更

- **TF 卡 CD 修正**：确认 MT7621 `ND_CLE`（ball G3）对应 GPIO#43；SD 模式下该 pad 为 SDXC 控制器的原生 `SD_CD` 输入。`&sdhci` 移除 `mediatek,cd-poll`，插拔检测由硬件完成，不再轮询。
- 实机验收：sysupgrade 到 `r0+43524-0b959e3f29`；`/proc/device-tree/mmc@1e130000/` 无 `cd-poll` 属性；插卡时 `mmcblk0` 正常出现（1-bit / 50 MHz high-speed）。
- 文档修正：所有相关描述已统一为“CD 接 MT7621 G3 / ND_CLE”。

### v1.6.1 变更

- **默认 LAN 改为 `192.168.66.1/24`**（DHCP 池 `192.168.66.100–200`）；`192.168.100.1/24` 保留给模组 RNDIS，避免与 LAN 冲突。实现：`board.d/02_network` 为 `melonpi,m21` 单独分支写入 `ipaddr/netmask`，首次启动由 `config_generate` 生成；DHCP 由 `uci-defaults/95-melonpi-dhcp` 设 `start=100`、`limit=101`。
- **TF 卡 / U 盘通用自动挂载**：镜像内置默认 `/etc/config/fstab`，`anon_mount=1`、`auto_mount=1`，不写任何 UUID 或固定分区。任意卡插入（开机前已插、运行中插入、换卡）都会由 `block hotplug` 自动挂到 `/mnt/<设备名>`（如 `/mnt/mmcblk0p1`、`/mnt/sda1`），支持 vfat/FAT32、exFAT、ext4；拔卡自动卸载。
- **不覆盖 extroot**：已挂载的 overlay 分区（如 `/overlay` 所在的 sda2）会被 `block` 跳过；启用 extroot 只需在 fstab 增加 `target /overlay` 的 mount 段（见下文），自动挂载不会重复挂载或覆盖它。
- 面板「外部接口」存储行改为显示 **已挂载 (/mnt/xxx)**，未挂载显示「未挂载」；新增 zh_Hans 词条。
- 实机验收：`sysupgrade -n` 后 LAN `192.168.66.1/24` 可登录、dnsmasq 生效区间 `192.168.66.100–200`、TF `/dev/mmcblk0p1` 开机自动挂到 `/mnt/mmcblk0p1`（FAT32 写读校验通过）、USB `sda1`/`sda2` 自动挂载、`/overlay` 仍为内置 mtdblock6（未被占用）；`unbind/bind 1e130000.mmc` 模拟拔插后卡自动重新挂载。

### v1.6.0 变更

- **TF（microSD）卡可用**：`&sdhci` 增加 `bus-width = <1>`，保留继承的 50 MHz `max-frequency` 与 `cap-sd/mmc-highspeed`。
- 根因定位（实机闭环）：`bus-width = <4>` 时 `mtk-msdc` 探测挂死、看门狗重启循环，降到 25 MHz legacy 仍挂；改为 1-bit 后 legacy 与 high-speed 均正常 → 问题在 4-bit 数据线（D1–D3），与高速时序无关。
- 卡检测：TF 卡 CD 接 MT7621 G3（ND_CLE / GPIO43）；SD 模式下该 pad 为 SDXC 控制器的原生 SD_CD 输入，DTS 不设置 `mediatek,cd-poll`，由硬件检测插拔。
- 面板存储行去重：`baseOf()` 只去掉分区后缀（`mmcblk0p1 → mmcblk0`），修复 `mmcblk0` 与 `mmcblk0p1` 同时显示。
- 未改内核与软件包清单；manifest 仅随 LuCI 包版本字符串变化。

### v1.5.1 变更

- 「路由器」卡空位新增「版本 / Version」行，取 `ubus call system board` 的 `release.revision`（回退 `release.version`）。
- 样式沿用 `.cpe-facts` 的 dt/dd（13px、行高 1.4、灰色标签、分隔线），第 8 项填满 4 列网格，不增加卡片高度。
- 新增 zh_Hans 词条 `Version` / `版本`。

### v1.5.0 变更

- `cpe_network` 改为通用模组识别：遍历 `/etc/config/qmodem` 的 `modem-device` 段，按 `network`/`path`/`state` 生成 `modemInterfaces`，不再只认 tricascade、不再写死 `SG500M2-X`。
- 型号、SIM、制式、频段、信号取自 `qmodem info` / `get_connect_status` / `network_info` / `get_current_band`；tricascade 仅作兼容分支；无数据返回 `present:false`。
- 前端蜂窝判定以后端 `modemInterfaces` / `cellular.interface` 为准，接口名正则只作兜底；无模组、无 SIM、未连接分别显示不同文案。
- 接口探测绑定源 IP（`ping -I <ipv4>`），修复 mwan3 策略路由导致 WAN 被误判离线的问题。
- 设备侧需要同步的配置（不随镜像分发）：`mwan3.2_1.add_by='modem'`；wan `track_ip` 建议改为 `223.5.5.5`、`119.29.29.29`。
- 延续 v1.4.2：外部接口分区标题；v1.4.1：USB/TF 并入接口卡；v1.4.0：存储只读采集；v1.3.0：总览布局与图标修复。
- 已知限制：本机模组在 SIM 插回后仍报 `sim_status=miss`，SIM 相关字段为空，需模组重新识别后再验收。
- 若浏览器仍显示旧样式或旧图标，请**硬刷新**一次（Ctrl+F5 / 清除站点缓存）；`dashboard_network.js` 本身不带版本参数。

### 用 U 盘扩展 overlay（extroot）

本版已具备 USB 存储与 ext4 支持，可把 overlay 迁移到 U 盘的 ext4 分区。先把目标分区格式化为 ext4（例如 `mkfs.ext4 /dev/sda2`），再编辑 `/etc/config/fstab`：

```
config mount
	option target '/overlay'
	option device '/dev/sda2'
	option fstype 'ext4'
	option enabled '1'
	option enabled_fsck '1'
```

要点：**必须写 `/dev/sda2`，不要用 UUID**。preinit 阶段的卷缓存识别不到 USB 分区，用 UUID 会在挂载 overlay 之前找不到设备，导致回落到内置 rootfs_data。启用 extroot 后内置 rootfs_data 不再用于 overlay。

## 已知限制

1. **只有 squashfs sysupgrade 镜像**。参考配置保留 `CONFIG_TARGET_ROOTFS_PARTSIZE=2048`（MiB），构建 ext4 变体会因超过 16 MiB flash 被丢弃并告警；squashfs 镜像不受影响。
2. **内核 PCI 代码仍会编译**。`CONFIG_PCI_SUPPORT` 由 mt7621 subtarget 的 Kconfig `select` 强制为 y，无法通过 `.config` 关闭；DTS 已删除全部 PCIe 节点，驱动不会绑定，但内核仍含 PCI 核心代码。要彻底移除需修改 `target/linux/ramips/Makefile` 的 subtarget `select`，会影响该树所有 mt7621 设备，本仓库未做。
3. **qmodem 依赖第三方 feed**：`https://github.com/FUjr/QModem.git`（main，固定 `d28f330e`）。上游未来变更可能导致需要重新适配。
4. 本板无无线，镜像内不含 wpad/hostapd；这是预期行为，不是缺包。
5. 仅在 16 MiB SPI NOR 的 MelonPi M21 上验证；未验证 32M 变体或其他板型。
6. 内存容量 256 MiB 由 bootloader 决定，DTS 不写死 memory 节点；更换 bootloader 参数会改变可用内存。
7. **内核模块必须与镜像同源**：本版内核为 `6.18.60~cbfbdaf4…`，只能使用同一棵树、同一 commit（`c4c69cfe`）编译出的 kmod。官方 snapshot 的 kmod 钉在 `6.18.60~6ddfb7f4…`，其他旧镜像的 kmod 也无法匹配，均不能安装。
8. **NTFS 不支持**：镜像只包含 vfat/exfat/ext4 驱动；如需要 NTFS，请自行编译 `kmod-fs-ntfs3` 或安装用户态 `ntfs-3g`（均未包含）。
9. **TF 卡只能 1-bit**：本板 4-bit 总线会挂死 `mtk-msdc`（看门狗重启循环），DTS 已固定 `bus-width = <1>`，请勿改回 4-bit；卡检测由 MT7621 G3/ND_CLE（SD_CD）硬件完成，不要加回 `mediatek,cd-poll`。

## 刷写注意事项

> 本仓库不提供、也不执行任何刷写操作，以下仅为说明。

1. 确认设备为 **16 MiB flash** 版本；不要把 32M 布局镜像写入 16M 设备。
2. 从原厂/旧固件升级：`sysupgrade -F immortalwrt-ramips-mt7621-melonpi-m21-squashfs-sysupgrade.bin`。刷机可保留配置或按需清空；从非本仓库旧固件升级、或跨内核对齐时建议不保留配置。该镜像 compat 为 1.1，保留旧 swconfig 配置会触发强制擦除提示。
3. 刷写前校验 SHA-256，刷写过程中不要断电。
4. 恢复方式：上电时按住 reset 约 5 秒进入 U-Boot 恢复页面（默认 `192.168.1.1`），上传同一镜像。
5. 首次启动会创建 rootfs_data 覆盖层，本版约 2.19 MB（2176 KiB）；如需更大空间，可按上文用 U 盘 ext4 分区做 extroot。

## 上游来源与许可

- ImmortalWrt：<https://github.com/immortalwrt/immortalwrt>，GPL-2.0-only。
- 板级 DTS 的初始版本参考 qooke/openwrt 提交 `8d7e4f7934`（MelonPi M21 16M/32M 双档支持），本仓库改写为单 profile 并删除 PCIe 节点。参考补丁保留在 `board/melonpi-m21.patch`。
- LuCI 主题与面板包来自板卡供应方提供的 `netdogg-cpe` 包，版权归其作者所有。
- 本仓库整体以 **GPL-2.0-only** 发布，完整文本见 [LICENSE](LICENSE)。

## 免责声明

本仓库的板级支持、构建脚本与固件按“现状”提供，不附带任何明示或暗示担保。刷写第三方固件存在设备变砖、数据丢失与保修失效的风险，请在理解风险并做好恢复准备后自行决定是否使用。作者不对因使用本仓库内容造成的任何直接或间接损失负责。
