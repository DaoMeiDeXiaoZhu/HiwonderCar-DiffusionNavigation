# 幻尔小车定点导航 · Diffusion Policy

用键盘示范一条室内路线，让幻尔 ROS 2 小车学习在障碍物之间选择前进速度和转向。实验采用固定起点与终点，部分采集回合会调整障碍物的位置。当前策略根据近期激光雷达观测输出速度指令。

<p align="center">
  <a href="https://daomeidexiaozhu.github.io/HiwonderCar-DiffusionNavigation/"><img src="docs/preview.webp" width="270" alt="幻尔小车在室内障碍物之间行驶，点击播放完整视频"></a>
</p>

<p align="center">
  <a href="https://daomeidexiaozhu.github.io/HiwonderCar-DiffusionNavigation/"><strong>▶ 在线播放完整演示</strong></a>　·　<a href="https://daomeidexiaozhu.github.io/HiwonderCar-DiffusionNavigation/DP.mp4">下载 DP.mp4</a><br>
  720 × 1280　·　30 fps　·　1 分 29 秒
</p>

## 小车如何选择下一步动作

1. **读取环境。** 将每帧雷达距离重采样为 360 个值，保留最近 4 帧，形成当前路况的短时记录。
2. **预测速度序列。** [Diffusion Transformer](DiffusionPolicy/train_diffusion_policy/model.py) 以观测为条件，通过 50 步 DDIM 去噪预测 12 组线速度和角速度。按 10 Hz 计算，这组动作覆盖 1.2 秒。
3. **只执行第一步。** [推理器](DiffusionPolicy/train_diffusion_policy/inference.py) 取序列的第一组速度，反归一化后交给 [ROS 2 节点](DiffusionPolicy/reality_run.py) 限幅并发布。下一个控制周期使用最新雷达数据重新预测。

**相机在哪个阶段使用？** 采集器要同时收到图像和雷达消息才会记录样本。默认训练配置为 `use_img=False`，真机节点也只订阅雷达。要把图像用于部署，还需实现相机订阅和与训练一致的预处理。

## 从专家示范到真机推理

在已加载 ROS 2 环境的终端运行。需要能导入 `rclpy`、`sensor_msgs` 和 `geometry_msgs`，并准备 PyTorch、NumPy、OpenCV、Zarr、pynput、Matplotlib 和 tqdm。仓库提供源码，训练数据和模型权重需自行生成。

```bash
git clone https://github.com/DaoMeiDeXiaoZhu/HiwonderCar-DiffusionNavigation.git
cd HiwonderCar-DiffusionNavigation/DiffusionPolicy
ros2 topic list
```

以下命令都从 `DiffusionPolicy/` 目录执行。先对照 [config.py](DiffusionPolicy/config.py) 核实话题和底盘速度范围。

| ROS 2 话题 | 消息类型 | 用途 |
|---|---|---|
| `/scan_raw` | `LaserScan` | 采集和推理读取雷达距离 |
| `/ascamera/camera_publisher/rgb0/image` | `Image` | 采集时记录相机画面 |
| `/cmd_vel` | `Twist` | 采集或推理节点发送线速度与角速度 |

### 1. 采集与检查

```bash
python collect_expert_experience/collect_data.py
```

用 **W / S** 前进或后退，**A / D** 左转或右转。松开按键后仍会沿用上一条指令，按**空格**将指令归零。停止小车后用 `Ctrl+C` 结束本回合，检查终端是否显示保存成功。少于 10 帧的回合会被跳过。

[采集器](DiffusionPolicy/collect_expert_experience/collect_data.py) 将图像、雷达和控制指令按回合写入 `collect_expert_experience/expert_data_collection/episode_*.zarr`。用下面的命令检查最新回合，核对画面、距离和转向是否对应。

```bash
python collect_expert_experience/check_data.py
```

### 2. 训练策略

```bash
python train_diffusion_policy/train.py
```

[数据集加载器](DiffusionPolicy/train_diffusion_policy/dataset.py) 在每个回合内构造观测和动作窗口。默认批大小为 32，学习率为 `3e-5`，训练 300 轮。[训练器](DiffusionPolicy/train_diffusion_policy/trainer.py) 将权重写入 `latest_dp_model.pth`。比较多次实验时，请先另存上一轮的权重。

### 3. 真机运行

先关闭采集节点，确认没有其他程序同时发布 `/cmd_vel`。首次测试请在隔离场地进行，核对底盘限速和独立急停。节点加载权重并收到雷达数据后会自动发送运动指令。

```bash
python reality_run.py
```

## 实验边界

- 当前输入没有显式目标坐标。演示反映了固定路线上的行为，尚未验证任意起终点导航。
- 训练代码未单独划分测试集。评估新布局时，建议按完整回合留出测试数据，避免相邻窗口跨集合重叠。
- 实测中部分深色障碍物的雷达回波不稳定，部分推理周期超过 100 ms。可同时记录推理耗时、碰撞次数和到达率，比较不同采样步数下的表现。

<details>
<summary>项目结构与算法图解</summary>

![目录结构](https://github.com/user-attachments/assets/eff235a8-b827-4385-92fc-5aa6579628bf)

![文件说明](https://github.com/user-attachments/assets/92dc6d3e-b585-47ed-bdf7-f0a528e35688)

![Diffusion Policy 流程](https://github.com/user-attachments/assets/38d2b14e-a747-472a-b798-6dda75559c6f)

</details>
