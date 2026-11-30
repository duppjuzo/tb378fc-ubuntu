# 硬件支持状态（v0.6.10 / Linux 7.4 统一架构）

目标设备：**联想小新 Pad Pro GT 13（TB378FC / `zhiyu` / Qualcomm SM8750P / 8GB/12GB + 256GB（主力验证机 12GB + 256GB） / 已解锁 Bootloader）**。

## 硬件模块与真机验证状态

| 硬件模块 | 驱动、补丁与用户态组件 | 真机实测状态（v0.6.10） |
|---|---|---|
| 显示面板与 DSC | `panel-novatek-nt36526` (`0001`) + `tb378fc-panel-bias` (`0002`) + VESA DSC 1.2 RC 参数编程 (`0011`) | **正常**：3504×2190 分辨率清晰无彩边，支持 DPMS 息屏唤醒 |
| 60/90/120/144Hz 刷新率 | `panel-novatek-nt36526` + `drm/msm` 双缓冲无缝 DFPS (`0003`) | **正常**：四档刷新率均对齐 ~183 MHz 压缩 DSI 链路时钟，桌面切换无黑屏 |
| 屏幕背光与亮度记忆 | 双路 `tb378fc-aw99706b` (`0002`) + `tb378fc-device-support 0.6.6` | **正常**：`40..4095` 精细调光；已修复 GNOME 50 自动亮度棘轮效应，冷重启与双系统互切后持久保持设定亮度 |
| 触控、手写笔与屏幕键盘 | `nt36536` (`0005` + `0014` 延迟固件加载) + GNOME 50 Wayland OSK (`keyboard.js` + Text Input v3) | **正常**：冷启动进桌面即刻响应触控（无需息屏重亮），4095 级压感正常，多窗口与 Chrome/Chromium 触屏自动呼出虚拟键盘 |
| 原厂磁吸触点键盘与触控板 | `lenovo_pogo_keyboard` + `qcom_geni_serial` 半双工 `tx-en-gpios` (`0015` + `0018` + `0019`, `0xa88000` @ `921600`) | **正常**：实体磁吸键盘按键、修饰键/多媒体快捷键、单/双/多指触控板手势及主机↔MCU 休眠/唤醒/FnLock/LED 双向通信均已真机实测通过 |
| GPU (Adreno 830) | `drm/msm` 7.4 + `tb378fc-mesa 26.2.6-0.2.2` + AppArmor GPU 放行 + `mutter 50.1+tb378fc2` | **正常**：Freedreno OpenGL/GLES（含 GMEM `fbfetch` 同步修复）与 Turnip Vulkan 1.4 硬件加速正常 |
| 视频硬解 (Iris VPU35) | `qcom-iris` (`0010`) + `tb378fc-iris-vaapi 0.4.0+git.4125b11-4` (`0007`) + `tb378fc-video-defaults 0.6.6` | **正常**：H.264 / HEVC / VP9 / **AV1** VA-API 硬解与 Chromium 兼容正常 |
| 音频（四扬声器 + 双麦） | 四路 `aw88480` + `wcd939x` (`0004`) + `tb378fc-audio 0.6.6` | **正常**：四扬声器随屏幕四向旋转自动重映射左右声道；双路模拟麦克风立体声录音正常 |
| USB-C & DP 音视频输出 | `dwc3-qcom` (`mode-switch` `0014`) + `ucsi_glink` + `mdss_dp0` + DP0 Audio (`0013` + `0014`) | **正常**：USB Host/Gadget、外接 5K 4-lane DP 显示器扩展桌面、热拔插防死机及 DP 数字音频输出正常 |
| 相机（前 8MP / 后 13MP） | `gc08a8` + `ov13b10` + `dw9807-vcm` (`0007`) + 横屏旋转 (`0012`) + `tb378fc-libcamera 0.7.2-0.2.2` + `v4l2loopback` | **正常**：前后摄画面方向正确，后摄 CDAF 自动对焦正常，休眠无镜头弹响，支持 V4L2 虚拟摄像头桥接 |
| 后置闪光灯 / 手电筒 | `leds-qcom-flash` (`pm8550_flash`) + `tb378fc-torch` | **正常**：动态 `seat0` / `video` 组鉴权控制正常 |
| 传感器、磁吸皮套与深度休眠 | `tb378fc-sensors 0.2.5` + SoCCP D3 (`0016`) + `&crypto` 禁用 (`0017`) | **正常**：四向重力旋转、皮套合盖/短按电源键自动 `s2idle` 休眠（实测 `cxsd`/`ddr` ~97% 深度塌陷）、绝对照度 LUT 自适应背光 |
| Wi-Fi 7 & 蓝牙 | WCN7860 (`ath12k` + `btqca` `0010`/`0014` + AOSP BQR + WirePlumber AAC/LDAC) | **正常**：Wi-Fi 7 高速连接、蓝牙高清音频与蓝牙键鼠/触屏键盘共存正常 |
| 内部存储、microSD 与内存 | UFS 4.0 MCQ + MGLRU + `zram` 磁盘回写 + `sdhc_2` microSD (`0020..0024`) | **UFS/zram 正常；microSD 已编译就绪**：8GB/12GB 通用保留内存布局；`sdhc_2` UHS-I SDR104 (`qcom,external-fb-clk`) 已合入并通过离线/DTB 审计 |
| 电池、充电、睿频与温控 | `qcom_battmgr` (`0006`/`0014`) + `schedutil` **4.32 GHz** Prime 睿频 (`0014`) + Oryon 118°C 被动降频 + 三档温控 | **正常**：充放电功率/电量显示正常，实机达成 4.32 GHz 单核睿频，支持省电/平衡/性能三档温控与持久化 |
| 同槽双系统互切 | `switch/tb378fc-switch` (`_a` / `_b` 自适应) + KernelSU 模块 | **正常**：ZUXOS (`2.0.10.320` 等) ↔ Ubuntu 26.04 双向一键切换稳定可靠 |

## 已知边界与隔离红线

- **严禁混入非本机板级驱动**：一加/小米专属快充芯片（`SC8547A` / SUPERVOOC）、一加 Pogo 键盘 / `CPS8601` 笔充及 16GB `ramoops@afff00000` 均已显式屏蔽。
- **手写笔无线充**：暂未纳入主线支持范围；联想原厂磁吸触点键盘与触控板（`0015`/`0018`/`0019`）已完成真机全功能实测。
- **闭源固件合规**：仓库与 Release 包均不分发联想/高通受限固件；由一键刷机脚本从用户本机 Android 分区现场提取注入。
