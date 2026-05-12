# V2V网络灵敏度分析(Matlab代码实现）

## 资源简介

本仓库提供V2V（Vehicle-to-Vehicle，车对车通信）网络中灵敏度分析的Matlab实现代码。灵敏度分析用于评估V2V通信链路在不同参数变化下的性能表现，包括信道条件、车辆移动速度、通信距离等因素对网络通信质量的影响。代码基于标准V2V通信模型，适用于科研、教学及工程验证。

## 主要内容

- V2V信道模型建立（基于几何随机信道模型）
- 关键参数灵敏度分析脚本（路径损耗、多径衰落、多普勒效应等）
- 可视化工具：参数变化对信噪比、误码率、吞吐量的影响曲线
- 示例数据集与基准测试用例
- 结果导出模块（支持.csv和.mat格式）

## 适用人群

- 从事V2X通信研究的在校学生
- 需要验证V2V网络性能的工程师
- 无线通信课程实验教学人员
- 对灵敏度分析方法感兴趣的Matlab用户

## 使用建议

1. 运行前确保Matlab已安装Communications Toolbox和Phased Array System Toolbox
2. 先运行`main_demo.m`查看完整工作流
3. 修改`config_params.m`中的车辆速度、通信频率、天线高度等参数进行自定义分析
4. 结果保存在`results/`目录下，可与理论值对比验证

## 学习路线建议

步骤1：理解V2V通信基础  
- 阅读IEEE 802.11p标准中关于V2V物理层的描述  
- 学习车辆移动对信道的影响（如多普勒频移计算）  

步骤2：掌握Matlab通信工具箱  
- 完成Matlab官方"Communications Toolbox入门"教程  
- 练习使用`comm.RayleighChannel`和`comm.AWGNChannel`对象  

步骤3：运行本仓库示例代码  
- 逐行阅读`main_demo.m`，理解每个函数作用  
- 调整参数后观察结果变化，形成直观认识  

步骤4：扩展分析维度  
- 增加车辆密度、道路拓扑等参数  
- 对比不同信道模型（如WINNER II, 3GPP TR 38.901）  

步骤5：应用至实际项目  
- 将灵敏度分析结果用于V2V协议设计或网络规划  
- 尝试将代码移植到Simulink环境进行系统级仿真  

## 相关资源推荐

更多学习资源可参考：
https://studentp.cloud

- V2V信道建模经典论文：M. Boban et al., "Impact of Vehicles as Obstacles in Vehicular Ad Hoc Networks," IEEE JSAC, 2011
- Matlab官方文档：V2X Communications with LTE and 5G NR (mathworks.com)
- 开源V2V仿真框架：Veins (veins.car2x.org)

## 注意事项

- 代码仅支持Matlab R2020a及以上版本
- 大规模仿真时建议使用并行计算工具箱加速
- 信道参数需根据实际测试环境校准
- 结果仅作参考，实际V2V系统需考虑硬件延迟和协议开销

## FAQ

### Q: 为什么运行后部分曲线显示为直线？

A: 通常是由于参数变化范围设置过小或步长过大。请检查`config_params.m`中的`param_range`和`step_size`变量，增大范围或减小步长后重新运行。

### Q: 能否直接用于5G NR V2V场景？

A: 本代码基于802.11p物理层，但可通过修改信道模型和调制方式适配5G NR。建议参考3GPP TR 38.901中的V2V信道参数进行替换。

### Q: 运行报错"未找到函数comm.V2VChannel"怎么办？

A: 该函数需要Communications Toolbox 7.0以上版本。请在Matlab命令窗口输入`ver`检查工具箱版本，或使用`which comm.V2VChannel`确认路径。如缺失，可联系作者获取替代实现。