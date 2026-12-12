<h1 align="center">
  🦾 努力，让世界听到RabbitRobot的声音 🤖
  <br />
  <img width="100%" src="./assets/images/hr.gif" alt="color divider" />
</h1>

<div align="center">
  <table width="68%">
    <tr>
      <td align="center" valign="middle">
        <img src="./assets/images/left.png" width="150" alt="left wing" />
      </td>
      <td align="center" valign="middle">
        <img src="./assets/images/RabbitRobot壁纸.jpg" width="200" alt="RabbitRobot logo" />
      </td>
      <td align="center" valign="middle">
        <img src="./assets/images/right.png" width="150" alt="right wing" />
      </td>
    </tr>
  </table>
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-snake-contrib/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./profile-snake-contrib/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution snake animation" src="./profile-snake-contrib/github-contribution-grid-snake.svg" />
</picture>

---

<h1 align="center">lijinghai · RabbitRobot</h1>

<p align="center">
  <strong>控制工程 · 自动驾驶 · ROS 2 机器人系统 · 具身智能VLN</strong>
</p>

<p align="center">
  <a href="https://lijinghai.github.io/RabbitRobot/" target="_blank">个人主页 / 项目文档</a> ·
  <a href="https://blog.csdn.net/Dorian15" target="_blank">CSDN 技术博客</a> ·
  <a href="https://space.bilibili.com/1339027047" target="_blank">B站视频记录</a> ·
  <a href="mailto:lijinghailjh@163.com">Email</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Research-%E8%87%AA%E5%8A%A8%E9%A9%BE%E9%A9%B6-2563EB?style=flat-square" alt="自动驾驶" />
  <img src="https://img.shields.io/badge/Robotics-ROS%202-111827?style=flat-square" alt="ROS 2" />
  <img src="https://img.shields.io/badge/Focus-%E5%A4%9A%E4%BC%A0%E6%84%9F%E5%99%A8%E8%9E%8D%E5%90%88-0F766E?style=flat-square" alt="多传感器融合" />
  <img src="https://img.shields.io/badge/Direction-VLN%20%2F%20Embodied%20AI-7C3AED?style=flat-square" alt="VLN and Embodied AI" />
</p>

## Robotics & Embodied AI

**机器人自主导航 · 具身智能 · 机器人系统研发**

控制工程硕士研究生，RabbitRobot 开发者。研究**长程视觉语言导航**，工程实践涵盖自建底盘、感知建图、规划控制与多模态模型部署。<br>Embodied AI · VLN · SLAM · ROS 2 · Real2Sim

**[🟠 个人网站 / Portfolio](https://lijinghai.github.io/)**　项目、视频与科研记录<br>[RabbitRobot 项目全集](https://lijinghai.github.io/RabbitRobot/) · [科研主页](https://lijinghai.github.io/RabbitRobotNav/) · [Email](mailto:lijinghailjh@163.com)

## Selected Projects

<table>
<tr>
<td width="50%" valign="middle">

[<img src="https://lijinghai.github.io/RabbitRobotNav/assets/2026-12-01/proposal-demo.jpg" width="100%" alt="长程 VLN 研究方法演示，机器人在室内场景中按指令导航">](https://lijinghai.github.io/RabbitRobotNav/#showcase)

</td>
<td width="50%" valign="middle">

[<img src="https://lijinghai.github.io/RabbitRobot/images/lightnav0/habitat-preview.gif" width="100%" alt="AMR V5.1 在 Habitat 单路线仿真中执行预测航点">](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo)

</td>
</tr>
</table>

**[Rabbit-RobotNav](https://lijinghai.github.io/RabbitRobotNav/)** · 硕士论文在研<br>机器人偏航后该回到哪里？为长程 VLN 设计恢复机制，从语义记忆中筛选可信历史观测，用时序证据诊断偏航，选取恢复锚点并独立复核。已开展[受控仿真](https://lijinghai.github.io/RabbitRobotNav/#results)，误报抑制与任务恢复待验证。

**[RabbitNav × LightNav-0](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html)** · Real2Sim<br>在 Habitat 复刻自建 AMR V5.1，接入上游模型，用车载画面和局部提示预测航点，在可通行区内执行。[单路线运动学仿真](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#status)行驶 **31.62 米**，距预设停点约 **22 厘米**。

<table>
<tr>
<td width="50%" valign="middle">

[<img src="https://lijinghai.github.io/projects/sweeper/assets/field-turning-20261105.jpg" width="100%" alt="清扫机器人在指定场地转弯的实车录像画面">](https://lijinghai.github.io/projects/sweeper/#demos)

</td>
<td width="50%" valign="middle">

[<img src="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/robotdog_vln_turn.jpg" width="100%" alt="Go2X 四足机器人平台实拍，Shadow 推理未控制运动">](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html)

</td>
</tr>
</table>

**[Sweeper 自主清扫机器人](https://lijinghai.github.io/projects/sweeper/)** · 实车验证<br>独立改造电路、搭建线束，接入底盘与传感器。用 ROS 2 / Nav2 实现覆盖规划与分段执行，开发 Web 控制台，排查雷达与 TF 时序偏差。指定场地小范围覆盖历史测试 **[39/46 通过](https://lijinghai.github.io/projects/sweeper/#validation)**。

**[MiniCPM-RobotTrack](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html#architecture)** · 跨平台部署<br>接入 RGB-D 与里程计，用最近邻插值缩放深度图，经 WebSocket 跨机传输，校验时间戳与数据新鲜度。[Go2X](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html#evidence) 锁定控制桥，18 秒完成 **140 次 Shadow 推理**，未发运动指令。[R1 Pro](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-r1-pro-vln.html#evidence) 本体 GPU 离线回放 **32 帧**实采图像，核验历史窗口与轨迹。

**[RabbitRobot AMR2](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-amr2.html)**<br>自建差速底盘，集成 CAN 驱动与 MID360，按 CAD 核对 TF 和 footprint。实车完成转向测试，Nav2 仅做指令空跑。

**[ROS 2 Web Console](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ros2-web.html)** · [源码](https://github.com/lijinghai/ljh_robot_ros2_web) · [界面截图](https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/ros2_web_single_nav.png)<br>用 React、TypeScript、Three.js 和 rosbridge 显示地图、点云与车体模型，监控状态，对照 RViz 核验单点目标下发。

<details>
<summary>更多项目与工具</summary>

- **硬件联调**　[EDULITE A3](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-edulite-a3-vla.html) · [OmniHand](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-omnihand-2025.html) · [DAS Ego × UMI 采集](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ego-umi.html)
- **定位规划**　[HandLiDAR](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-handlidar.html) · [多传感器融合建图](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-d435-l1-rtabmap.html) · [CoveragePath 仿真](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-coverage.html)
- **设备接入**　[Gemini 335](https://github.com/lijinghai/ljh_Gemini335) · [Jetson 与 IMU](https://github.com/lijinghai/RabbitRobot-JetsonOrinSuper_MPU6050-ROS2)
- **应用开发**　[Research Desk](https://github.com/lijinghai/ljh-research-desk) · [WarmSearch 全栈](https://github.com/lijinghai/WarmSearch) · [全部](https://lijinghai.github.io/#projects)

</details>

## Technical Expertise

<img src="https://skillicons.dev/icons?i=python,cpp,pytorch,ros,linux,git,ts,threejs" width="306" alt="Python、C++、PyTorch、ROS、Linux、Git、TypeScript、Three.js">

**具身研究**　VLN / VLM · 语义记忆 · 偏航恢复 · LeRobot / VLA 接入中<br>**感知定位**　LiDAR · RGB-D · IMU · FAST-LIO2 · RTAB-Map · EKF<br>**规划控制**　Nav2 · MPPI · 覆盖规划 · 航点跟踪<br>**系统集成**　ROS 2 · TF2 · CAN · Gazebo · Habitat · MoveIt 2<br>**开发部署**　Python · C++ · PyTorch · Linux · Jetson · TypeScript

## Open Source

- **[D435 × L1](https://github.com/lijinghai/RabbitRobot-D435-L1lidar-RTABMap-ROS2)**　接入 IMU，配置 RTAB-Map 融合建图。
- **[Jetson × MPU6050](https://github.com/lijinghai/RabbitRobot-JetsonOrinSuper_MPU6050-ROS2)**　适配 ROS 2 驱动并可视化 IMU 数据。
- **[Gemini 335](https://github.com/lijinghai/ljh_Gemini335)**　适配 Orbbec 驱动，对齐深度图并生成彩色点云。

## Portfolio & Contact

**[完整作品集](https://lijinghai.github.io/)** · [RabbitRobot 文档与演示](https://lijinghai.github.io/RabbitRobot/) · [邮件联系](mailto:lijinghailjh@163.com)

关注具身智能、自主导航、自动驾驶规划控制及机器人系统研发。欢迎交流、科研合作与职业机会。

## Find Me

除了 GitHub，你也可以在这些平台找到 RabbitRobot 的公开更新和联系方式。

| 小红书 | 微信 | B站 |
| :---: | :---: | :---: |
| <img src="./assets/images/find-me-xiaohongshu.jpg" alt="小红书：理想主义的焊工日记" width="300" /> | <img src="./assets/images/find-me-wechat.png" alt="微信：理想主义的焊工日记" width="300" /> | <a href="https://space.bilibili.com/1339027047" target="_blank"><img src="./assets/images/find-me-bilibili.jpg" alt="B站：理想主义的焊工日记" width="300" /></a> |
| **理想主义的焊工日记**<br />小红书号：`RabbitRobot2025` | **理想主义的焊工日记**<br />扫码添加我为朋友 | **理想主义的焊工日记**<br /><a href="https://space.bilibili.com/1339027047" target="_blank">UID: 1339027047</a> |
