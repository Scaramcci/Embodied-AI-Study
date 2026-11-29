# 自录两段视频：交付验证

验证对象：plan-self-recorded-stages.md / implement-self-recorded-stages.md；本地基准提交fa55c5e，2026-11-29。本次新增内容未提交，分支保持main。

## Implementation Status

六个计划阶段完成：输入哈希与完整时间线；HuRo前端；两种机器人合成；Do as I Do全段跟踪；EgoInfinity重建与后处理；逐阶段导出、同步对比、表格和离线展示。输入两段各覆盖四项目，附原生数据、实际脚本与日志。

## Automated Verification Results

- validate_media.py：74个视频逐帧完整解码；帧率和预期帧数一致；两段原片SHA256一致；两套EgoInfinity最终4D数组与索引检查通过。
- validate_da.py：192/127帧完整索引，平移、四元数、网格有限；四元数单位化；手网格有效帧统计一致；优化帧192/108。
- 尺度回退专项：108个已优化帧修改前后最大差0；19个跳过帧与原始平移×参考系数最大差0。证据provenance/fallback_scale_validation.json。
- compose_stages.py、timing_report.py、build_results.py、build_gallery.py执行成功；索引59个独立阶段视频。
- package_delivery.py检查入口本地链接、生成各文件SHA256，并执行ZIP全成员CRC验证。归档结果见package_manifest.json及ZIP旁的sha256。

## Code Review Findings

处理范围与计划一致。Ego2Robot共享HuRo前端，耗时表明确分开。HuRo使用FK/PyTorch3D预览合成；人工任务描述不标为VLM输出。Do as I Do使用static_camera手重建并跳过非有限锚定手；无手帧保留参考尺度位姿，原始输出另附。两个手物项目未执行机器人MPC或真机动作。

数值完整性不等于几何准确性。盒盖EgoInfinity中段姿态与原片有差异、手物有间距；Do as I Do瓶子中段网格偏大，结果表已说明。所有比较保持输入时间线，15FPS结果不加速；静态转台明确标为视角展示。

## Manual Testing Required

助手已检查首中尾结果图、模型页面与离线入口截图；未将其记为用户验收。用户可解压后打开index.html，播放两段对比，打开四个4D页面旋转与拖动进度条。在实际汇报电脑上确认浏览器视频解码和投屏尺寸即可。

## Recommendations

Critical：无未解决的交付阻塞。

Important：讲解时区分机器人视频合成与手物4D重建，保留缺失观测、相机假设与复现适配说明。

Nice to Have：在正式展示设备上全屏试播。

Follow-Up：若要比较几何精度或可执行性，另采相机/物体真值并做机器人验证；当前两段不提供这些结论。

## References

- [计划](plan-self-recorded-stages.md)
- [实现](implement-self-recorded-stages.md)
