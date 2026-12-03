---
tags: [linux, m5, h264, rtsp, 视频, 项目1]
aliases: [M5, H264, RTSP, 视频方向]
created: 2026-09-30
---

# M5 · H.264 硬编码 + RTSP 推流（简历项目1 升级）

> 时间：1/11–2/10 ｜ 主线：把 M4 的 jpg 采集升级成「H.264 硬编码 + RTSP 推流」
> **八股前置延续**：每周末继续简历 + 八股 + 模拟面试
> 目标：2/10 前确保两个核心项目（V4L2 + TCP）封箱可写进简历

## 📋 章节清单

### 1. 视频编码基础（12/2 上午原理全过）
- [x] 为什么需要编码：640×480 YUYV 一帧 614KB，30fps ≈ 18MB/s，一分钟 ≈ 1GB——必须压缩
- [x] 帧类型：I 帧（完整/独立解码/最大）、P 帧（前向参考/只存差异）、B 帧（双向参考/最省但增延迟，实时要关）
- [x] 硬编码 vs 软编码：软编=CPU 跑算法（A55 编 1080p 吃满）；硬编=VPU 专用电路固化压缩算法，CPU 只喂帧/取码流
- [x] 码率/分辨率/帧率三角取舍：码率是预算上限，分辨率/帧率涨而码率不给够→画质降
- [x] MPP 是什么：瑞芯微媒体处理平台，MPI 统一接口屏蔽芯片差异（3566/3568/3588 应用代码不改）

### 2. H.264 编码实现（12/2 下午跑通 GStreamer 路线）
- [x] 板端路线：GStreamer + `mpph264enc` 插件（插件在、VPU 节点 `/dev/mpp_service` 正常；FFmpeg 无 rkmpp 编码器，路线 B 排除）
- [x] 把 V4L2 采集的 YUYV 喂给编码器 → 出 H.264 码流：`v4l2src ! videoconvert ! mpph264enc`，12/2 VLC 播放成功
- [ ] 封装成 Annex-B / 深入原生 MPP C API（MPI 函数指针 `mpi->encode_send_frame()`）——后续深入，先用插件跑通
- [ ] 第一个 demo 命令存档：`gst-launch-1.0 -e v4l2src device=/dev/video9 num-buffers=150 ! video/x-raw,format=YUY2,width=640,height=480 ! videoconvert ! video/x-raw,format=NV12 ! mpph264enc ! h264parse ! mp4mux ! filesink location=/tmp/m5_first.mp4`（150帧/5.5s/698KB）

### 3. 网络推流（12/3 达成；走 UDP 裸流，非完整 RTSP）
- [x] RTSP/RTP/RTCP 关系：RTSP 控制（遥控器，554/live555 8554）、RTP 传码流（序列号判丢包+时间戳同步）、RTCP 质量反馈（接收端发 RR 包，发送端调码率）
- [x] **实际走 RTP over UDP**：板子无 `test-launch`/`rtspclientsink`（apt 装包被 DNS 卡住），止损用现成的 `rtph264pay ! udpsink`，PC 用 SDP 文件 + VLC 收流，12/3 画面打通
- [ ] 完整 RTSP（带 session control）：待板子装上 `rtspclientsink` 或 `gst-rtsp-server` 后升级；原理已掌握（上午 8 题），只差组件
- [ ] PC VLC 拉 `rtsp://...` 播放（当前是 SDP + UDP，非 RTSP URL）

### 4. 备选备份轨：STM32 + FreeRTOS（仅追 MCU 岗才做）
- [ ] 江科大 STM32-HAL 教程（CubeMX / ADC / OLED / UART / 队列）
- [ ] FreeRTOS 任务/队列/信号量
- [ ] 传感器采集 demo（项目3 备选）

## 🎯 验收
- [x] 区分「硬编码」「软编码」「RTSP 协议」能讲清楚（12/2 上午 8 题全过）
- [x] 板端 H.264 硬编码 → 封装 mp4 → PC VLC 播放（12/2 达成，`/tmp/m5_first.mp4` 698KB）
- [x] 板端摄像头 → H264 硬编 → **网络实时推流** → PC VLC 观看（12/3 达成，RTP over UDP + SDP；非完整 RTSP，见坑位 #5）

## 🐞 我的坑位
1. **MPP 吃 NV12，UVC 摄像头出 YUYV**：管线必须加 `videoconvert ! video/x-raw,format=NV12`，否则 mpph264enc 协商失败。这也是 RGA/色彩空间转换模块的价值所在。
2. **探测命令敲错地方**：12/2 把板端侦察命令敲在 WSL（提示符 `xiaohan@LAPTOP-IHSPECTRR`），全空——必须在板子 `root@atompi-ca1:~#` 下跑。WSL 的 GStreamer 是 x86 版，和板子 aarch64 版完全独立。
3. **`-e` 参数不能省**：`gst-launch-1.0 -e ...` 的 EOS 让 mp4mux 写文件头（moov）；直接 Ctrl+C 会得到坏文件，VLC 打不开。配合 `num-buffers=150` 让源自动结束。
4. **长命令用 PuTTY 右键粘贴**：手敲长命令在窄窗口会自动换行，在换行处按回车会把命令切断（M4 踩过）；右键粘贴整条命令，只按一次回车。
5. **RTSP 组件缺失 → UDP 裸流兜底**：板子 `which test-launch` 无、`rtspclientsink` MISSING、`rtph264pay` OK；apt 装 `gstreamer1.0-plugins-good/rtsp` 被 DNS 卡住（`mirrors.aliyun.com` 解析失败，出口不通公网）。止损用 `rtph264pay ! udpsink host=PC_IP port=1234` + PC 上 SDP 文件 + VLC，零安装打通。**这是 RTP over UDP，不是完整 RTSP**——面试如实讲，并说清"加 rtspclientsink 就是 RTSP，原理我懂"。
6. **读终端输出要看清 `[OK]` vs `[MISSING]`**：12/3 我把 `[MISSING] rtspclientsink` 看成 `[OK]`，白下载了 MediaMTX。教训：关键输出逐字读，不确定就放大截图。
7. **PC 端 VLC 没预装**：Windows 文件对话框里选不到 VLC，开始菜单搜不到——微软商店装 VideoLAN 官方版（4.7星）；文件对话框不显示桌面新文件时，直接手动输入完整路径 `C:\Users\XIAOHAN\Desktop\m5.sdp`。
8. **UDP 裸流花屏**：VLC 画面有轻微马赛克/发散伪影——UDP 丢包的典型表现。优化方向：VLC 网络缓存调 3000-5000ms、改用 RTP over RTSP(TCP)、或降码率。不影响"推流成功"判定。

## 💾 代码/命令归档
- 2026-12-02 首个硬编码 demo 命令见"章节2"（存 mp4）
- 2026-12-03 网络推流命令（RTP over UDP）：
```
gst-launch-1.0 v4l2src device=/dev/video9 ! video/x-raw,format=YUY2,width=640,height=480,framerate=30/1 ! videoconvert ! mpph264enc bps=1000000 gop=30 rc-mode=cbr ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=192.168.1.5 port=1234
```
- PC 端 SDP 文件 `m5.sdp`（桌面）：`c=IN IP4 192.168.1.5` / `m=video 1234 RTP/AVP 96` / `a=rtpmap:96 H264/90000` / `a=fmtp:96 packetization-mode=1`
- 网络：板子 eth0 `192.168.1.100/24`，笔记本 WLAN `192.168.1.5`，ping 3ms/0%丢包
- 侦察结论：板子 GStreamer 路线；`mpph264enc`/`rtph264pay` 在、`mpi_enc_test`/`mpp_info_test` 在、`/dev/mpp_service` 正常、**无 rkmpp/test-launch/rtspclientsink**
- 后续整理进 `linux-v4l2-camera/v2_h264_rtsp/`

## 📚 参考
- FFmpeg 官方文档 / live555
- 板子厂商 H.264 编码示例（RKMPP / omx）
- 江科大 STM32-HAL、keysking FreeRTOS（备份轨）

## 🔗 衔接
- 采集地基见 [[M4-V4L2摄像头项目]]
- 网络地基见 [[M3-Linux系统编程]]
- 收尾见 [[M6-求职冲刺]]
