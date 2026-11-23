# Orin 自动驾驶小车 内核更新前备份（2026-11-23）

Jetson AGX Orin（JetPack 5.1.5 / Ubuntu 20.04 / ROS1 Noetic）上 UniAD 规划 + WHEELTEC senior_akm 底盘闭环项目的**可再生性差、体积小**的核心资产。大文件（引擎/onnx/视频/图像/vendor）在本机 tar 备份中，见下。

## 仓库内容

| 目录 | 内容 | 原始位置 |
|---|---|---|
| `docs/` | 阶段性报告（附录A-E全部实验记录）、复现教程（含坑速查）、搭建手册、轮趣官方PDF教程 | `~/ROS1/` |
| `ros/uniad_bridge/` | UDP→cmd_vel 桥接节点（含轴序修复、稀疏路点插值、steer_gain、全部 .bak 历史版本）+ launch | `~/ROS1/wheeltec_robot/src/uniad_bridge/` |
| `ros/uniad_integration/` | 闭环/干跑/纯推理脚本（closedloop、dryrun、run_uniad_udp 等） | `~/ROS1/uniad_integration/` |
| `datasets/` | 4 套推理输入元数据：39帧(单场景)/240帧(7场景)/119plus(121帧)/69帧原始备份。均为 raw float32 .bin + info.txt | `~/liruozhan/toOrinV2/uniad_trt_input*` |
| `inference_app/enqueueV2/` | TensorRT 推理应用源码（含修改过的 main.cpp：数值dump+UDP输出+NaN跳过）、build 产物、CMakeLists | `~/liruozhan/toOrinV2/DL4AGX_min/uniad-trt/inference_app/` |
| `inference_app/dependencies/` | 应用依赖源码 | 同上 `DL4AGX_min/uniad-trt/dependencies/` |
| `engine_build_commands.md` | 4 个引擎（fp16/fp32/int8_cnn/fp16_n901）的完整 trtexec 构建命令 | 提取自构建日志 |

## 本机 tar 备份（不在本仓库，位于 Orin `~/backup_pre_kernel_update_2026-11-23/`）

| 文件 | 内容 |
|---|---|
| `ROS1_full.tar` | 整个 ~/ROS1（7.9G：catkin工作空间、wheeltec_robot、vendor、原始zip） |
| `engines_onnx.tar` | 5 个 .engine + onnx/ 目录（~3.1G） |
| `DL4AGX_min.tar` | 完整推理目录含输出dump/图像（4.4G） |
| `videos_240.tar` | 可视化视频（258M） |
| `datasets_meta.tar` | 数据集元数据 + 全部引擎构建日志 *.log（~900M） |

## 恢复要点

1. ROS 工作空间：解包 `ROS1_full.tar` 到 `~`，`cd ~/ROS1/wheeltec_robot && catkin_make`；udev 规则见复现教程第 9 节。
2. 引擎：内核/TensorRT 版本不变时直接用 `engines_onnx.tar` 里的 .engine；若 TensorRT 升级需按 `engine_build_commands.md` 重建（engine 不跨 TRT 大版本）。
3. 推理应用：`inference_app/enqueueV2/` 恢复后重新 `cmake && make`（build/ 里的二进制是 aarch64 + TRT 8.5 专用）。
4. 数据集图像：`datasets/` 只有元数据；1600×900 图像可从 H800 `/data/nuscenes` 按复现教程第 18 节重新导出，或从 `DL4AGX_min.tar` 恢复。
5. 闭环链路验证方法、固件转向真值表、NaN 场景首帧规律等全部在 `docs/阶段性报告` 附录 C/D。

## 敏感信息

文档中的密码已替换为占位符；私钥、.git-credentials 未纳入本仓库。
