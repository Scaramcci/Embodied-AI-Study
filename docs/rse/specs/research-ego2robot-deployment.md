# Ego2Robot 部署调研

日期：2026-11-28。范围：官方合成代码、既有 HuRo/EgoInfinity 复现产物和当前服务器。

## 问题与范围

在用户指定服务器复现人手到平行夹爪以及机器人视频合成，提供可重跑脚本和可检查输出。先以已有手部姿态进入官方流水线；输入估计与机器人重定向分别标注来源。

## 代码与资源

- 官方仓库 https://github.com/www-Ye/ego2robot_blog ，本次下载 main 源码归档，保留归档 SHA256；本地源码在 tutorials/ego2robot/upstream。
- `ego2robot/processors/action_processor.py:113` 提取虚拟指尖、TCP、开口；`:158` 构建旋转矩阵。普通关键点顺序为 wrist=0、thumb=4、index=8、middle=12。
- `ego2robot/processors/robot_inpaint/processor.py:1673` 映射物理开口；`:1709` 将通用抓取坐标变换成机器人 attachment_site 坐标；`:2353` 搜索基座。
- `ego2robot/processors/base_processor.py:361` 读取双向逐帧相机外参；`:428` 读取每帧深度。
- HuRo 的 `pipeline/stage8_robot_retarget.py:321` 明确 kpts3d 为相机系，cam_pose 为 OpenCV camera-to-world；configs/allex.yaml:70 明确 MediaPipe 关键点排列，匹配 Ego2Robot 普通输入分支。
- 当前远端两张 RTX 3090 24 GB，驱动 570.124.04，Ubuntu 20.04。CUDA 求和和 MuJoCo OSMesa 128×128 实际渲染通过。
- SAM3 与 ProPainter 权重可复用；SAM3 环境 Python 3.12.16、PyTorch 2.8.0+cu128。新建 venv 使用已有 site-packages 只读依赖，新增包写入独立目录。

## 方案与边界

第一段采用 HuRo 的 92 帧揭盖片段，读 Parquet 的手与相机标注；这些是模型估计，不是真值。本次不依赖 EgoInfinity pickle 缓存。分割与修复重新运行官方处理器。先验证无深度合成，随后按可获得的深度来源单独标记深度合成；不能将前端替换说成完整官方 raw-video 路径。

## 来源

- [官方 README](https://github.com/www-Ye/ego2robot_blog)
- 本机 tutorials/egoinfinity/WHISK.md
- 已读取用户指定的 HuRo 与 EgoInfinity 两个聊天。
