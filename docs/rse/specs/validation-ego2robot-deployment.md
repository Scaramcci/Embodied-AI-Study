# Ego2Robot 部署验证

日期：2026-11-28。验证本次工作区新增脚本与官方提交244a4ee02f02b2e93e94a81f27963597e0815ce6，依据[计划](plan-ego2robot-deployment.md)及[实施记录](implement-ego2robot-deployment.md)。

## 实施状态

服务器资源检查、独立环境、已有手姿适配、官方合成各阶段、DA3深度、LeRobot导出、本地同步全部完成。没有改写官方源文件。

## 自动检查

- CUDA张量求和及MuJoCo128×128离屏渲染通过。
- prepare_huro.py验证视频/Parquet92帧对应、相机矩阵与三维点约定。
- verify_geometry.py在主环境和新建仅NumPy环境均通过，输出cmp一致。
- validate_result.py通过：92帧，旋转正交性1e-6容差、关节/位姿有限、Panda0–80mm开口、输出源帧编号、四视频长度和FPS。
- validate_lerobot.py通过：V2.1，92行57列，下一帧状态对齐、末帧重复、视频长度FPS与任务文本。
- 本地bash -n和Python py_compile通过。comparison.mp4已下载，可逐帧解码。

完整数值见`tutorials/ego2robot/results/lid/validation.json`和`results/lerobot/Panda/validation.json`。

## 审阅发现

官方valid_left/right在该版本记录IK接受情况，而非检测存在。脚本报告额外区分80/50个原始手观测、78/44个过滤后观测和42个过渡帧。对齐深度误差9.28cm，文档保留此限制。初轮验证曾使用错误的LeRobot列名，按官方state/actual字段修正后，所有双臂列检查通过。

## 人工验收

已抽查第12帧四阶段图，确认人手去除和Panda合成。用户仍可播放全部3.07秒，对夹爪与容器盖的接触位置、遮挡边缘和修复效果作判断；未将用户视觉验收标为完成。

## 后续建议

若以本例做训练，保留手观测与过渡标志，并根据任务要求筛选；若要求完整原论文视频前端，需另跑WiLoR+DynHaMR，不能把HuRo输入适配计为该前端复现。

## References

- [计划](plan-ego2robot-deployment.md)
- [实施记录](implement-ego2robot-deployment.md)
- [中文教程](../../../tutorials/ego2robot/README.md)
