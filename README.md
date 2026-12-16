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

<h3 align="center">
  <a href="https://lijinghai.github.io/">欢迎访问我的个人主页 →</a>
</h3>

<p align="center">看实车演示，读长程 VLN 研究记录</p>

## Robotics & Embodied AI

**机器人自主导航 · 具身智能 · 机器人系统研发**

我是控制工程硕士研究生，也是 [RabbitRobot](https://lijinghai.github.io/RabbitRobot/) 的提出者、创造者和开发者。我自建移动底盘，集成传感器和 ROS 2 导航系统，研究<strong>长程视觉语言导航（VLN）</strong>中的偏航诊断与任务恢复。

**Career Interests**　具身导航 · 自动驾驶规划控制<br>**核心能力** [具身智能算法研究](https://lijinghai.github.io/RabbitRobotNav/#method) · [自主导航与规划控制](https://lijinghai.github.io/projects/sweeper/#workflow)　[机器人系统研发](https://lijinghai.github.io/RabbitRobot/#amr2) · [多模态模型部署与跨平台适配](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html#architecture)

### 核心研究 · 长程 VLN

<table>
<tr><td height="159">

[<img src="https://lijinghai.github.io/RabbitRobotNav/assets/2026-12-01/proposal-demo.jpg" align="left" width="260" alt="Rabbit-RobotNav 长程视觉语言导航研究演示">](https://lijinghai.github.io/RabbitRobotNav/#showcase) **[Rabbit-RobotNav](https://lijinghai.github.io/RabbitRobotNav/)** · 硕士论文在研

**机器人提前停下，如何判断它走错了？** 我研究如何结合地标和指令进度诊断偏航，从历史观测中选取恢复锚点。一组 Gazebo 实验中，3 次提前停车均触发返回，但 3 次正常停车也都误报。地标核验与任务恢复待验证。

`语义记忆` `偏航诊断`　[研究方法](https://lijinghai.github.io/RabbitRobotNav/#method) · [实验记录](https://lijinghai.github.io/RabbitRobotNav/#results)

</td></tr>
</table>

### 仿真与实车验证

<table>
<tr><td height="159">

[<picture><source media="(prefers-reduced-motion: no-preference)" srcset="https://lijinghai.github.io/RabbitRobot/images/lightnav0/habitat-preview.gif"><img src="https://lijinghai.github.io/RabbitRobot/images/lightnav0/habitat-poster.jpg" align="left" width="260" alt="自建 AMR V5.1 在 Habitat 室内场景中的行驶回放"></picture>](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo) **[RabbitNav × LightNav-0](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html)** · 单路线运动学仿真

我在 Habitat 复刻自建 AMR V5.1，用画面和局部提示预测航点，再接入控制器。车模行驶 **31.62 米**，停车距预设点约 **22 厘米**。

`Real2Sim` `航点跟踪`　[导航回放](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo) · [验证范围](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#status)

</td></tr>
<tr><td height="159">

[<img src="https://lijinghai.github.io/projects/sweeper/assets/build-front-view.jpg" align="left" width="260" alt="自主清扫机器人原型的双边刷、底盘和电控实物">](https://lijinghai.github.io/projects/sweeper/#validation) **[Sweeper 自主清扫机器人](https://lijinghai.github.io/projects/sweeper/)** · 场地实测

我改造电路和线束，实现覆盖路径分段执行，排查转弯时雷达与 TF 的时间偏差。指定场地 46 次实测，**39 次通过、7 次失败**，最长连续通过 22 次。

`Nav2` `覆盖规划`　[现场视频](https://lijinghai.github.io/projects/sweeper/#demos) · [逐轮记录](https://lijinghai.github.io/projects/sweeper/#validation)

</td></tr>
</table>

### 机器人系统与模型部署

<table>
<tr><td height="159">

[<img src="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/amr2_field_test_18s.jpg" align="left" width="260" alt="自建 AMR2 在实验室转向测试">](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-amr2.html) **[RabbitRobot AMR2](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-amr2.html)** · 底盘联调

我装配差速底盘，接入 CAN 驱动与激光雷达，按 CAD 尺寸核对传感器坐标和底盘轮廓。实车已完成转向测试，Nav2 仅做指令空跑，自主导航待验证。

`MID360` `TF`　[机械与电控](https://lijinghai.github.io/RabbitRobot/#amr2) · [联调记录](https://lijinghai.github.io/#project-4)

</td></tr>
<tr><td height="159">

[<img src="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/robotdog_vln_turn.jpg" align="left" width="260" alt="Go2X 四足机器人平台实拍，模型测试仅做影子推理">](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html) **[MiniCPM-RobotTrack](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html#architecture)** · 跨平台部署

我为 Go2X 适配 RGB-D 与里程计，经 WebSocket 跨机传输，检查时间戳与数据新鲜度。**18 秒完成 140 次 Shadow 推理**，控制桥锁定，未发运动指令。在 R1 Pro 本机部署模型，离线回放 32 帧实采图像，核验历史窗口与轨迹输出。

`ROS 2` `PyTorch`　[Go2X 实测](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html) · [R1 Pro 回放](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-r1-pro-vln.html#evidence)

</td></tr>
<tr><td height="159">

[<img src="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/ros2_web_multi_nav.png" align="left" width="260" alt="ROS 2 Web 控制台的多点导航地图、路径和状态面板">](https://github.com/lijinghai/ljh_robot_ros2_web) **[ROS 2 Web Console](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ros2-web.html)** · 开源控制台

我通过 rosbridge 同步车体状态，在浏览器中叠加地图、点云和路径。已对照 RViz 核验单点导航结果，支持多点导航与重定位。

`React` `Three.js`　[界面演示](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ros2-web.html) · [查看源码](https://github.com/lijinghai/ljh_robot_ros2_web)

</td></tr>
</table>

**操作与数据采集**　已联调 [EDULITE A3 机械臂](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-edulite-a3-vla.html) 和 [OmniHand 灵巧手](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-omnihand-2025.html)，用 [DAS Ego × UMI](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ego-umi.html) 采集双手操作素材。LeRobot / VLA 正在接入，闭环控制待验证。

## 核心技术 · Skills

<img src="https://skillicons.dev/icons?i=python,cpp,pytorch,ros,linux,git,ts,threejs" width="326" alt="Python、C++、PyTorch、ROS、Linux、Git、TypeScript、Three.js">

<table>
<thead><tr><th width="96">技术方向</th><th>技术栈</th></tr></thead>
<tbody>
<tr><td>感知建图</td><td>LiDAR、RGB-D、IMU 融合，FAST-LIO2、RTAB-Map、Cartographer、EKF</td></tr>
<tr><td>规划控制</td><td>Nav2、MPPI、覆盖路径规划、航点跟踪</td></tr>
<tr><td>系统集成</td><td>ROS 2、TF2、CAN、URDF、ROS 2 Control、MoveIt 2、Gazebo、Habitat</td></tr>
<tr><td>开发部署</td><td>Python、C++、TypeScript、Java、Linux、Jetson、Git</td></tr>
</tbody>
</table>

## 开源与实践 · Open Source

- **机器人系统**　[D435 与 L1 雷达融合建图](https://github.com/lijinghai/RabbitRobot-D435-L1lidar-RTABMap-ROS2) · [Jetson 上的 MPU6050 接入](https://github.com/lijinghai/RabbitRobot-JetsonOrinSuper_MPU6050-ROS2)
- **相机与工具**　[Gemini 335 官方驱动适配](https://github.com/lijinghai/ljh_Gemini335) · [Research Desk 文献工作台](https://github.com/lijinghai/ljh-research-desk) · [个人网站源码](https://github.com/lijinghai/lijinghai.github.io)
- **工程记录**　[HandLiDAR 手持建图](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-handlidar.html) · [CoveragePath 覆盖规划](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-coverage.html)
- **早期开发**　WarmSearch 失物招领 · [Spring Boot 服务](https://github.com/lijinghai/WarmSearch) · [Vue 管理端](https://github.com/lijinghai/WarmSearch-Web) · [UniApp 客户端](https://github.com/lijinghai/WarmSearch-uniapp)

**近期动态**　[最近更新的仓库](https://github.com/lijinghai?tab=repositories&sort=updated) · [项目与实验记录更新](https://github.com/lijinghai/lijinghai.github.io/commits/main/)

## Find Me

除了 GitHub，你也可以在这些平台找到 RabbitRobot 的公开更新和联系方式。

| 小红书 | 微信 | B站 |
| :---: | :---: | :---: |
| <img src="./assets/images/find-me-xiaohongshu.jpg" alt="小红书：理想主义的焊工日记" width="300" /> | <img src="./assets/images/find-me-wechat.png" alt="微信：理想主义的焊工日记" width="300" /> | <a href="https://space.bilibili.com/1339027047" target="_blank"><img src="./assets/images/find-me-bilibili.jpg" alt="B站：理想主义的焊工日记" width="300" /></a> |
| **理想主义的焊工日记**<br />小红书号：`RabbitRobot2025` | **理想主义的焊工日记**<br />扫码添加我为朋友 | **理想主义的焊工日记**<br /><a href="https://space.bilibili.com/1339027047" target="_blank">UID: 1339027047</a> |
