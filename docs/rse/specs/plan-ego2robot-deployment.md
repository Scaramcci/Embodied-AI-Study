# Ego2Robot 短片复现计划

日期：2026-11-28。状态：短片部署、运行、自动验证完成；用户视觉验收待进行。分支：codex/ego2robot-reproduction。
依据：[部署调研](research-ego2robot-deployment.md)。按用户的部署请求连续执行。

## 目标与当前状态

将已有三维手部与相机估计接入 Ego2Robot 官方合成代码，输出 Panda 视频、逐帧目标和实际关节状态。服务器资源与软件渲染已验证；SAM3、ProPainter 权重在共享盘。

## 执行方式

1. 独立环境 `/226040255/.setup-ego2robot/venv`，官方源码 `/226040255/Ego2Robot`。命令：`python -m pip install -e /226040255/Ego2Robot`。验证 CUDA 张量求和与 MuJoCo OSMesa 渲染。
2. 编写 `tutorials/ego2robot/prepare_huro.py`：读取明确的 Parquet/video，校验92帧、相机刚体变换、手点有限性，输出标准 hand_data NPZ、相机 JSON/NPZ；`python prepare_huro.py --output /226040255/Ego2Robot/lesson-lid/0`。
3. 使用官方 `scripts/run_pipeline.py --config lesson-lid.yaml --demo-dir lesson-lid/0 --mode action,smoothing`；验证 TCP/开口公式和旋转正交性。
4. 同一入口依次运行 `arm_segmentation`、`hand_inpaint`、`robot_inpaint`；每步检查输出存在、帧数一致、数值有限。真实有效率与跟踪误差据实记录，不修改过滤标准以制造成功。
5. 下载视频、动作与验证记录，保存环境清单、输入哈希、源码归档哈希、配置和精确命令。使用新建最小环境重跑核心几何验证。

## 验收

自动：视频可解码，帧数与数值表对齐；宽度在机器人范围；旋转正交；记录左右有效标志、IK误差、手缺失数量。
人工：检查夹爪位置、遮挡与背景修复，交由用户查看最终视频。

## 执行结果

上述五阶段已完成。补齐官方DA3-LARGE-1.1，最终启用深度合成；另用兼容PyTorch2.7的独立环境完成官方LeRobot0.3.3导出。92帧、1个episode，数值和视频对齐检查通过。核心几何在全新NumPy环境重跑一致。
完整记录见[实施报告](implement-ego2robot-deployment.md)与[验证报告](validation-ego2robot-deployment.md)。

## 范围

本次复现短片数据合成，不进行18,561小时数据生产和VLA预训练。初始输入来自HuRo姿态估计，未将其称为官方WiLoR+DynHaMR前端复现。软件渲染不修改MuJoCo模型几何。

## 风险与处理

依赖接口不兼容时保留局部补丁；每个补丁记录原因和验证。手缺失保留标志，由官方插值处理；没有深度时不声称完成真实物体遮挡判断。
