# HiwonderCar-DiffusionNavigation

幻尔 ROS 2 小车定点导航 · 专家轨迹采集、Diffusion Policy 训练与真机推理。

小车沿固定起点到终点的路线行驶。每隔 0.1 秒记录图像、雷达与速度消息，并在部分回合调整障碍物布局。当前 [配置](DiffusionPolicy/config.py) 将 `use_img` 设为 `False`，采集到的图像默认不参与策略推理。

## 从示范到部署

| 步骤 | 入口 | 操作 |
|---|---|---|
| 1. 采集 | [collect_data.py](DiffusionPolicy/collect_expert_experience/collect_data.py) | 连接 ROS 2 小车，用 `ros2 topic list` 核对传感器和速度话题 |
| 2. 训练 | [train.py](DiffusionPolicy/train_diffusion_policy/train.py) | 核对数据路径、输入模态与训练配置 |
| 3. 推理 | [reality_run.py](DiffusionPolicy/reality_run.py) | 加载对应权重，检查推理耗时是否超过 100 ms |

## 项目结构

<img width="2192" height="430" alt="yuque_diagram (2)" src="https://github.com/user-attachments/assets/eff235a8-b827-4385-92fc-5aa6579628bf" />

## 文件说明

<img width="1520" height="1086" alt="image" src="https://github.com/user-attachments/assets/92dc6d3e-b585-47ed-bdf7-f0a528e35688" />

## 算法流程

![DiffusionPolicy原理图](https://github.com/user-attachments/assets/38d2b14e-a747-472a-b798-6dda75559c6f)

## 专家经验收集

https://github.com/user-attachments/assets/0a444c84-ca71-4c39-8b26-645a966f7de8

## 效果演示

https://github.com/user-attachments/assets/130df01c-9889-4b2a-a7b5-6d99af24b2ab

## 已知限制与改进方向

- 示范覆盖范围有限。可补充接近墙面时减速、倒车和重新选路的轨迹，并增加障碍物布局变化。
- 雷达对部分黑色障碍物探测不稳定。可比较加入图像前后的表现，同时记录推理延迟。
- 当前没有独立测试集。建议按完整回合划分训练集和验证集，避免相邻帧泄漏。
- 部分推理超过 0.1 秒。可对比不同扩散步数下的耗时和导航成功率。
