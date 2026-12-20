# 001 · B550M / Ryzen 5 5600

[English](../../en/001-b550m-ryzen-5600/README.md)

[返回案例库](../README.md)

**已进入 macOS。Metal 基础渲染、H.264 和 HEVC 短片硬解通过。Wi-Fi 唤醒后曾断网，关闭 Power Nap 后待复测。**

## 硬件清单

2026-12-20 从运行中的 macOS 采集。设备名称与驱动版本来自系统报告，验收结果见下表。

| 项目 | 型号或版本 | 备注 |
| --- | --- | --- |
| 主板 | B550M（机主提供） | 厂商和完整型号待确认 |
| BIOS / UEFI | American Megatrends | 主板 BIOS 版本和设置变更未确认 |
| CPU | AMD Ryzen 5 5600 | 6 核 12 线程，系统报告 3.5 GHz |
| 核显 | 未检测到 | 系统仅列出下方独显 |
| 独显 | NVIDIA GeForce RTX 5060 Ti | 8 GB，PCI ID `10DE:2D04` |
| 内存 | 16 GB DDR4 | 2 × 8 GB，系统报告 3600 MHz，A、B 通道各一条 |
| NVMe 1 | YMTC PC411-512GB-B | 固件 YM360362，链路 8.0 GT/s |
| NVMe 2 | WD_BLACK SN7100 1TB | 固件 7615M0WD，链路 16.0 GT/s |
| 有线网卡 | Realtek RTL8168H/8111H | PCIe 千兆以太网，PCI ID `10EC:8168` |
| Wi-Fi | Realtek RTL8852CE | PCI ID `10EC:C852`，AirPort_RTW89 0.8.0，固件 0.27.129.4 |
| 蓝牙 | 系统报告 BCM_4350C2 | UART，实际硬件型号未核实 |
| 音频 | Realtek ALC897 | 前后模拟接口，默认输出为后置模拟接口 |
| 数字音频 | NVIDIA HDMI/DP | 系统报告 8 声道 |
| USB 输入设备 | PX USB Entry Keyboard、EWEADN E11 | 未检测到触控板 |
| 显示器 | H27T22S | 2560 × 1440 @ 144 Hz，系统报告 Thunderbolt/DisplayPort |

## 系统与引导

- 当前系统为 macOS 26.7.4（25G429）。
- OpenCore 版本变量为 `DBG-109-2026-10-21`。
- SMBIOS 机型为 `MacPro7,1`，系统报告的固件版本为 `2094.80.5.0.0`。该值不能用来确定主板 BIOS 版本。
- 系统概览将 CPU 标为 Intel Core i5。上表采用 `machdep.cpu.brand_string` 读取的型号。
- 显示报告列出 NVMTL / NVK 和 Metal 4。基础渲染实测见下表，长期稳定性待验证。

## 已加载的部分内核扩展

以下版本来自本机 `kmutil showloaded`，仓库中尚未包含这些文件。

| 组件 | 版本 | 用途 |
| --- | --- | --- |
| Lilu | 1.7.3 | 内核补丁框架 |
| VirtualSMC | 1.3.9 | SMC 模拟 |
| NVMeFix | 1.1.4 | NVMe 电源管理 |
| RealtekRTL8111 | 2.4.2 | 有线网络 |
| com.rtw89.front、com.rtw89.driver | 0.8.0 | 无线网络 |
| RestrictEvents | 1.1.7 | 系统事件处理 |
| WhateverGreen | 1.7.2 | 图形补丁 |
| NVRM、NVRMFB、NVAccel、NVRMAGDC | 3.4.1 | NullMoth 显卡驱动组件 |
| USBToolBox | 1.2.0 | USB 端口映射支持 |

## 验收记录

以下结果来自 2026-12-18 至 12-20 的本机测试。短片测试只核对解码路径和输出帧数，未测持续播放帧率。

| 项目 | 结果 | 现象与处理 |
| --- | --- | --- |
| 冷启动、重启、关机 | 部分验证 | 已进入系统。12 月 18 日有 6 份关机停顿报告，原因待查。未做连续开关机测试 |
| NVMe | 基础检查通过 | 系统盘为 YMTC PC411。两盘 SMART 均为 Verified，未做全盘检测 |
| 显示输出 | 已确认 | H27T22S 当前输出 2560 × 1440 @ 144 Hz，未测动画实际帧率 |
| Metal 渲染 | 基础测试通过 | 离屏三角形绘制回读 65,536 个像素，全部符合预期。桌面图标异常见下方 |
| H.264、HEVC | 硬解通过 | VideoToolbox 强制硬解，两种编码分别通过 1080p30（30/30 帧）和 4K60（120/120 帧），硬件解码属性均为真 |
| VP9、AV1 | 支持受限 | VP9 强制硬解创建会话失败（-12906）。AV1 支持查询返回否，未用片源实测 |
| 音频输入与输出 | 未测试 | 待逐项验证前后接口、麦克风和显示器音频 |
| 有线网络、蓝牙 | 未测试 | 待验证有线传输、蓝牙配对和唤醒后重连 |
| Wi-Fi | 日常连接可用 | 5 GHz、80 MHz、双空间流。重连后网关 3 次探测均成功，HTTPS 访问正常 |
| USB 端口与速率 | 未测试 | 已识别键鼠，待逐口核对速率及睡眠后识别情况 |
| 睡眠与唤醒 | 有异常 | 手动睡眠后可唤醒，曾出现 Wi-Fi 显示已连接但无法上网 |
| 电源管理 | 已核对配置 | 12 月 20 日交流供电设置为 `hibernatemode 0`、`powernap 0`、`womp 0`、`tcpkeepalive 1`、`sleep 0`、`displaysleep 0`、`disksleep 10`。未测功耗 |

## 排障与更新

| 日期 | 问题或改动 | 处理方法 | 复测结果 |
| --- | --- | --- | --- |
| 2026-12-18 | VideoToolbox 初测返回 -12902 | 跳过无格式描述的起始标记，再以有效视频样本创建会话 | H.264 和 HEVC 硬解通过，未更换驱动 |
| 2026-12-18 | App 面板的「查找」图标出现紫色残影 | 对照原始图标，重新注册「查找」和「播客」，重启图标服务与 Spotlight | 残影仍在。Spotlight 日志有 NVMTL 纹理写入警告，独立纹理测试通过，因果关系未确认 |
| 2026-12-19 | 唤醒后 Wi-Fi 无法上网，日志显示 DHCP 租约终止、IPv4 地址移除 | 手动开关 Wi-Fi 恢复连接。随后单独关闭 Power Nap | 12 月 20 日确认设置生效，尚未确认能否避免复发 |

下次复测时，手动睡眠后唤醒，先保留现场，依次检查 Wi-Fi 链路、DHCP 租约、默认网关、DNS 和代理连通性，再决定是否重连。
