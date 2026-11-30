# 联想小新 Pad Pro GT 13（TB378FC）Ubuntu 26.04 LTS（v0.6.10）刷机与发布说明

适用设备：**Lenovo Xiaoxin Pad Pro GT 13（`TB378FC` / `zhiyu`，Snapdragon 8 Elite / SM8750P，8GB/12GB + 256GB，已解锁 Bootloader）**。  
系统版本：**Ubuntu Desktop 26.04 LTS (`resolute`)** + **Linux 7.4-rc2 (`sm8750/v7.4-dev`)** + **24 个 TB378FC 原子补丁（`0001..0024`）**。

---

## 一、相比以往方案与通用上游项目的核心优势

本项目基于 `linux-sm8750-erhai` / `onepluspad-2pro-mainline` 与 `linux-zhiyu` 的 SM8750P 公共主线成果构建，但针对 **TB378FC** 与 **Ubuntu 26.04 (GNOME 50)** 做了大量专有工程修复与发布级封装：

1. **严格的 TB378FC 板级隔离与 8GB/12GB 通用安全内存布局**
   - 显式屏蔽一加/小米专属快充芯片（`SC8547A` / SUPERVOOC）、一加 Pogo 键盘（`KEYBOARD_ONEPLUS_POGO`）、`CPS8601` 笔充等非本机驱动。
   - 采用经过 8GB/12GB 内存空洞验证的 `ramoops@c2000000` 布局（绝不套用 16GB 机型的 `ramoops@afff00000`），配合按 `/proc/meminfo` 动态伸缩的 `zram`（支持 `lz4 -> zstd` 二级重压缩及冷页磁盘回写），8GB 与 12GB 机型均可安全稳定运行。
2. **原生同活动槽位（`_a` / `_b` 自适应）安全双系统，不破坏原厂 AVB 与 GPT**
   - 针对 TB378FC 原厂 ABL **不支持 `fastboot boot`（Header v2）** 且 **拒绝 `vbmeta Flags=3`（`--disable-verity`）** 的限制，本项目全程保留未修改的原厂 `vbmeta`（`Flags=0`），使用本地生成的 RSA-4096 密钥对 **Android Header v4** 启动三件套签名。
   - **彻底禁用危险的 `qbootctl -s` 跨槽切换**，支持在 OTA 升级后的 `_b` 槽或 `_a` 槽原位实现 Android（KernelSU 模块）↔ Ubuntu（桌面快捷方式）秒级安全互切。
3. **跨平台“零私钥/零闭源分发”一键刷机向导**
   - 无需配置 WSL2、交叉编译工具链或 Linux 环境：仅依赖 **Python 3.10+ 标准库 + `adb`/`fastboot`**，Windows / Linux / macOS 均可直接运行。
   - **合规与本机适配**：公开刷机包不包含任何联想/高通受限固件或个人私钥；安装时由向导自动从你自己的平板原厂分区提取签名固件（`adsp`、`cdsp`、`vpu35_4v.mbn`、`gen80000_zap.mbn`、自动切片 `aw882xx_acf.bin`、触控与无线/传感器校准），并自动校验本机 `dtbo` 符号 100% 覆盖与本地 AVB 签名。
   - 同时支持**首次无损分区装机**、**已有分区重装**、**保留用户数据的原地升级**与 **Fastboot 紧急恢复**。
4. **硬件与桌面体验深度闭环（超越“能开机”的日常可用度）**
   - **原厂磁吸触点键盘与触控板全功能可用**（`0015` / `0018` / `0019`）：修复协议偏移、PPP 校验和与半双工 `qcom_geni_serial` `tx-en` 时序，实机验证按键、修饰键/快捷键、多指触控板与主机↔MCU 休眠/唤醒/FnLock 双向通信全部正常。
   - **真·深度休眠 `s2idle`**（`0016` / `0017` + `tb378fc-sensors 0.2.5`）：打通 SoCCP D3 与禁用 TZ-owned `&crypto`/`&lpass_wsa*`，实测 `cxsd`/`ddr` 塌陷率约 **97%**，支持短按电源键自动休眠与磁吸皮套合盖休眠。
   - **高刷显示、图形渲染与视频硬解**：3504×2190 @ 60/90/120/144 Hz 无缝切频（VESA DSC 1.2）、Mesa 26.2.6 Adreno 830 Freedreno `fbfetch` 花屏根治 + AppArmor GPU 权限放行、Iris VPU35 H.264/HEVC/VP9/AV1 VA-API 硬解、绝对照度 LUT 自适应背光与开机亮度记忆。
   - **冷启动触控、OSK 与多媒体外设**：冷启动进桌面即刻触控（无需息屏重亮）、GNOME 50 多窗口/Chrome 触屏自动呼出虚拟键盘、四扬声器四向随屏旋转 + 双麦录音、USB-C 5K DP 音视频输出（含热拔插防死机）、前后摄横屏摆正与 CDAF 自动对焦、Oryon 4.32 GHz 原生睿频，以及 microSD 卡槽（`sdhc_2` UHS-I SDR104，离线编译与 DTB 审计就绪）。

---

## 二、需要准备什么环境

### 1. 平板端前置条件
- **设备型号**：联想小新 Pad Pro GT 13（`TB378FC`，8GB/12GB + 256GB）。
- **已解锁 Bootloader**（Unlock Bootloader）。
- **原厂系统与 Root 权限**：
  - 平板当前处于可正常启动的原厂 **ZUXOS**（`_a` 或 `_b` 活动槽位均可）。
  - 在「设置 → 开发者选项」中开启 **USB 调试**，连接电脑并勾选「始终允许」。
  - 安装 **KernelSU**（LKM 模式刷入对应槽位的 `init_boot`），打开 KernelSU App →「超级用户」→ 为 **`Shell (com.android.shell)`** 开启授权。
- **数据备份**：首次双系统安装需要对 `userdata` 无损缩容以划分 `ubuntu` 分区，**首次分区过程中会执行 `fastboot -w` 清空 Android 用户数据**，请务必提前备份重要资料！

### 2. 电脑端环境要求
- **操作系统**：Windows 10/11、Linux 或 macOS 均可。
- **Python 环境**：安装 **Python 3.10 或更高版本**（Windows 安装时请勾选 `Add python.exe to PATH`；**无需**安装额外第三方 pip 包）。
- **ADB 与 Fastboot 工具**：安装官方 Android SDK `platform-tools`（确保命令行可直接执行 `adb` 与 `fastboot`，或者直接将解压后的 `platform-tools/` 文件夹放到刷机包解压目录下）。
- **驱动程序（仅 Windows）**：确保设备管理器在 ADB 与 Fastboot 模式下均能正常识别设备（未出现黄色感叹号；Fastboot 模式需有正常的 Android Bootloader Interface 驱动）。

### 3. 刷机包文件清单（`v0.6.10`）
请确保以下 4 个文件完整下载并校验 `SHA-256` 无误：
1. `tb378fc-ubuntu-v0.6.10-flash-kit.zip`（一键向导、内核/initramfs、`.deb`、切换器与签名工具）
2. `ubuntu-26.04-tb378fc-v0.6.10-arm64-rootfs.squashfs.part00`
3. `ubuntu-26.04-tb378fc-v0.6.10-arm64-rootfs.squashfs.part01`
4. `SHA256SUMS.txt`

---

## 三、如何刷机（完整操作步骤）

### 第一步：解压与放置分卷
1. 将 `tb378fc-ubuntu-v0.6.10-flash-kit.zip` 解压到一个**纯英文路径**目录（例如 `D:\tb378fc-v0.6.10\`）。
2. 将 `ubuntu-26.04-tb378fc-v0.6.10-arm64-rootfs.squashfs.part00` 与 `.part01` 直接放入解压后的根目录（与 `install.py` 同级，或放入其中的 `rootfs/` 子目录）。
3. 使用数据线将处于 ZUXOS 桌面且已开启 USB 调试的平板连接到电脑（建议直连主板 USB 口，避免使用劣质扩展坞）。

### 第二步：启动一键刷机向导
- **Windows**：双击运行目录内的 `flash-windows.bat`
- **Linux / macOS**：在目录内打开终端执行：
  ```bash
  chmod +x flash-linux.sh && ./flash-linux.sh
  ```

向导启动后会自动校验型号（必须为 `TB378FC`）、活动槽位（`_a` 或 `_b`）及 `adb` / `fastboot` 连接状态。

### 第三步：按场景选择刷机模式

#### 场景 A：首次全新双系统装机（选择 `[1]`）
首次安装分为两个连续阶段：
1. **阶段 1（划分 `ubuntu` 分区）**：
   - 向导自动备份本机原厂 `boot` / `init_boot` / `vendor_boot` / `dtbo` / `vbmeta` 与 GPT 表头至本地 `backups/<序列号>/stock_<槽位>/`（只读保护，请妥善保存）。
   - 输入 `YES` 确认后，向导自动生成临时 RAM 分区镜像（`v4-setup`）重启进入内存环境，无损切分 `ubuntu` 分区（默认 `120 GiB`），完成后自动退回 Fastboot、恢复原厂 Android 启动镜像并执行 `fastboot -w`。
2. **阶段 2（写入 Ubuntu 26.04 并激活双系统）**：
   - 平板重启进入全新 ZUXOS 后，简单完成开机向导，重新开启 **USB 调试**，重新安装 KernelSU 并为 **`Shell (com.android.shell)`** 授予 root 权限。
   - **再次运行 `flash-windows.bat` / `./flash-linux.sh` 并选择 `[1]`（或 `[2]`）**：向导检测到 `ubuntu` 分区已存在，会自动推送并校验 RootFS、并行解压写入 `ubuntu` 分区、从本机提取闭源固件、完成本机 AVB 签名并安装 KernelSU 切换模块。
   - 刷写完成后重启即进入 Ubuntu 26.04，按 GNOME 初始向导创建个人账户即可使用。

#### 场景 B：已有 `ubuntu` 分区一键重装（选择 `[2]`）
- **不动 GPT 分区表、不清空 Android 数据**。
- 自动保留/备份当前 Android（含 KernelSU）三件套，重刷全新的 Ubuntu 26.04 (`v0.6.10`)、重新注入本机固件与切换模块。

#### 场景 C：保留用户数据原地升级（选择 `[3]`）
- **保留 Ubuntu 分区内的个人文件、软件与账户**。
- 自动挂载现有 `ubuntu` 分区，升级全套 `debs/*.deb`、更新内核 Header v4 启动三件套与切换器配置。

---

## 四、日常双系统一键互切与注意事项

| 切换方向 | 操作方法 |
|---|---|
| **Android → Ubuntu** | 打开 **KernelSU** App →「模块」→ 找到 **TB378FC Ubuntu Switch** → 点击 **「操作 (Action)」**，校验 SHA-256 后自动重启进入 Ubuntu |
| **Ubuntu → Android** | 在 Ubuntu 应用菜单点击 **「切换到 Android」** 图标（或终端执行 `sudo tb378fc-switch to-android`），自动校验写回 Android 三件套并重启进入 ZUXOS |

**切记安全红线**：
- 切勿手动执行 `fastboot flash vbmeta ... --disable-verity` 或 `qbootctl -s`；
- 若误操作导致无法进系统，可使用向导的 **`[4]` Fastboot 紧急恢复**（或手动将 `backups/<序列号>/stock_<槽位>/` 下的 `boot`/`init_boot`/`vendor_boot` 刷回原活动槽位）。
