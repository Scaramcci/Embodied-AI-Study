# Ego2Robot 短片复现结果

2026-11-28。[计划](plan-ego2robot-deployment.md)，[调研](research-ego2robot-deployment.md)。

已完成已有手姿输入路径：HuRo估计输入→官方动作重定向/平滑→SAM3→ProPainter→官方DA3推理及深度对齐→Panda基座搜索/IK/MuJoCo深度合成→官方LeRobot导出。

当前服务器为两张RTX3090 24GB，Ubuntu20.04，驱动570.124.04。项目在`/226040255/Ego2Robot`，主/导出环境在`/226040255/.setup-ego2robot`，使用OSMesa离屏渲染。旧环境未直接安装或升级包，新venv复用其只读site-packages。

新增本地文件在`tutorials/ego2robot`：prepare_huro.py、prepare_depth.py、verify_geometry.py、validate_result.py、validate_lerobot.py、activate.sh、run_lid.sh、lesson-lid.yaml、README.md。官方源码未修改。大文件和输出只落盘，不提交到项目历史。

## 输出与检查

92帧、30FPS、456×256。左/右手原始观测80/50帧，过滤后78/44帧；42帧为过渡。官方IK有效标志92帧，不能作为观测完整性指标。Panda左右关节均92×7、数值有限；开口范围符合物理约束。SAM3全部帧有掩码，四阶段视频帧数一致。DA3以31个抽样帧推理并插值到92帧，对齐2729个手部点，RMSE0.0928米。

LeRobotV2.1包含1episode、92行、57列。验证双臂位置、四元数、关节和夹爪的action等于下一帧state，末帧重复；视频解码帧数、FPS和任务文本一致。文件已同步到`tutorials/ego2robot/results`。

## 遇到的问题

PyArrow26要求NumPy2，与官方numpy<2冲突，固定19.0.1。官方输入要求video_rgb_imgs.mkv，适配器补齐FFV1视频。FFmpeg会读取标准输入，批量远端命令统一重定向/dev/null。LeRobot0.3.3要求较旧PyTorch，导出移入独立2.7环境。DA3安装保留已验证PyTorch，补齐实际推理所需包，不安装非必需xformers/gsplat。

自动审批拒绝对EgoInfinity pickle进行反序列化；后续使用HuRo Parquet/NPZ/JSON输入完成任务，没有绕过拒绝，也没有遗留对pickle的依赖。

## Reproducibility

Ego2Robot归档提交244a4ee02f02b2e93e94a81f27963597e0815ce6，由tar PAX comment确认；源码与DA3模型SHA256、DA3提交、输入视频与Parquet哈希、两环境pip freeze和配置均保留。精确运行入口为`source /226040255/Ego2Robot/activate.sh; bash run_lid.sh`。随机形态池只有Panda，颜色随机化关闭；未对神经网络推理设定额外随机种子，不主张跨硬件逐比特一致。

全新`geometry-clean`环境仅安装numpy==1.26.0，运行verify_geometry.py，输出与主环境cmp完全相同。该独立复跑覆盖核心几何；整条神经网络流程在继承依赖的独立venv中实跑，尚未在完全隔离的新机器重建。

## 剩余范围

用户可观看comparison.mp4进行视觉验收。当前产物是短片合成复现，未复现官方raw-video WiLoR+DynHaMR前端、全规模数据或VLA实验。原始手姿与深度估计误差影响接触与遮挡，IK残差不能替代这些误差。
