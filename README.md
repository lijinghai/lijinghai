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

<h1 align="center">李京海 · Jinghai Li</h1>

<p align="center">
  <strong>RabbitRobot 创造者</strong> · 控制工程硕士研究生<br>
  专注于<strong>具身智能与机器人自主导航</strong>
</p>

<p align="center">
  我从搭建自研 AMR 做起，用 ROS 2 和 Nav2 做实车建图、路径规划与导航调试。<br>
  我也在仿真中复现实车和室内场景（<strong>Real2Sim</strong>），研究<strong>长程视觉语言导航（VLN）</strong>，设计导航评测基准。
</p>

<p align="center">
  <strong><a href="https://lijinghai.github.io/">个人主页 →</a></strong> ·
  <a href="https://lijinghai.github.io/RabbitRobot/">文档</a> ·
  <a href="https://blog.csdn.net/Dorian15">博客</a> ·
  <a href="https://space.bilibili.com/1339027047">B站</a> ·
  <a href="mailto:lijinghailjh@163.com">邮件</a>
</p>

<table>
<tr>
  <td width="33%" align="center" valign="top">
    <a href="https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-amr2.html"><img src="./assets/images/projects/amr2_field_test_18s.jpg" width="280" alt="我搭建的 AMR2 双轮差速底盘正在实验室进行转向测试"><br><strong>自建底盘</strong></a><br>
    <strong>AMR2</strong><br>转向实测
  </td>
  <td width="33%" align="center" valign="top">
    <a href="https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo"><img src="./assets/images/projects/habitat-poster.jpg" width="280" alt="自建 AMR 在 Habitat 中的仿真导航回放"><br><strong>导航仿真</strong></a><br>
    <strong>31.62 米</strong><br>单条路线
  </td>
  <td width="33%" align="center" valign="top">
    <a href="https://lijinghai.github.io/projects/sweeper/#validation"><img src="./assets/images/projects/build-front-view.jpg" width="280" alt="Sweeper 指定场地小范围覆盖测试，46 次中 39 次完成遍历并停车"><br><strong>实车清扫</strong></a><br>
    <strong>39 / 46</strong><br>实测通过
  </td>
</tr>
</table>

### 具身导航研究与仿真 · 长程 VLN 与 Real2Sim

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/amr-real-to-sim.jpg"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/amr-real-to-sim.jpg"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/amr-real-to-sim.jpg"><img src="./assets/images/projects/amr-real-to-sim.jpg" align="left" width="260" alt="RabbitNav 平台的 AMR V5.1 实车与 Habitat 仿真车模对照"></picture>](https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg) **Rabbit-RobotNav** · 从实车到仿真

我把自建 **AMR V5.1** 的底盘、相机和雷达布局复刻到 **Habitat**，研究机器人如何结合沿途画面，执行“穿过客厅，在第二个门口停下”这样的多步指令。

[实车与仿真车模对照](https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg) · 相关论文待发表

</td></tr>
</table>

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px) and (prefers-reduced-motion: no-preference)" srcset="./assets/images/projects/habitat-preview.gif"><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/habitat-poster.jpg"><source width="92%" media="(max-width: 443px) and (prefers-reduced-motion: no-preference)" srcset="./assets/images/projects/habitat-preview.gif"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/habitat-poster.jpg"><source width="94%" media="(max-width: 554px) and (prefers-reduced-motion: no-preference)" srcset="./assets/images/projects/habitat-preview.gif"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/habitat-poster.jpg"><source media="(prefers-reduced-motion: no-preference)" srcset="./assets/images/projects/habitat-preview.gif"><img src="./assets/images/projects/habitat-poster.jpg" align="left" width="260" alt="自建 AMR V5.1 在 Habitat 室内场景中的行驶回放"></picture>](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo) **RabbitNav × LightNav-0** · 仿真航点导航

LightNav-0 根据车载画面和局部提示预测航点，我将航点接入仿真控制器。仿真车沿一条室内路线行驶 **31.62 米**，进入预设范围后停车。

[导航回放](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo) · [实验条件](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#status)

</td></tr>
</table>

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/sim-scene-collision.png"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/sim-scene-collision.png"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/sim-scene-collision.png"><source width="48%" media="(max-width: 1249px)" srcset="./assets/images/projects/sim-scene-collision.png"><img src="./assets/images/projects/sim-scene-collision.png" align="left" width="240" alt="室内 3DGS 场景与长桌周围的碰撞边界"></picture>](./assets/images/projects/sim-scene-collision.png)[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/sim-rgb-depth.png"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/sim-rgb-depth.png"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/sim-rgb-depth.png"><source width="48%" media="(max-width: 1249px)" srcset="./assets/images/projects/sim-rgb-depth.png"><img src="./assets/images/projects/sim-rgb-depth.png" align="left" width="212" alt="仿真相机在同一时刻采集的 RGB 图和深度图"></picture>](./assets/images/projects/sim-rgb-depth.png) **Real2Sim** · 从扫描到仿真

我用三维扫描仪采集室内环境，将重建的 3DGS 场景导入 **Isaac Sim**，为障碍物添加碰撞体，接入激光雷达和 RGB-D 相机。

[场景与碰撞体](./assets/images/projects/sim-scene-collision.png) · [RGB-D 图像](./assets/images/projects/sim-rgb-depth.png)

</td></tr>
</table>

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/sim-nav2-route.png"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/sim-nav2-route.png"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/sim-nav2-route.png"><source width="48%" media="(max-width: 1249px)" srcset="./assets/images/projects/sim-nav2-route.png"><img src="./assets/images/projects/sim-nav2-route.png" align="left" width="233" alt="Nav2 绕障仿真中的长桌与走廊到达画面"></picture>](./assets/images/projects/sim-nav2-route.png)[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/sim-benchmark-tasks.png"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/sim-benchmark-tasks.png"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/sim-benchmark-tasks.png"><source width="48%" media="(max-width: 1249px)" srcset="./assets/images/projects/sim-benchmark-tasks.png"><img src="./assets/images/projects/sim-benchmark-tasks.png" align="left" width="219" alt="导航评测中的物体导航与行人跟随仿真画面"></picture>](./assets/images/projects/sim-benchmark-tasks.png) **导航验证与评测** · Benchmark

我用 **Nav2** 完成绕障仿真。我设计并实现的评测基准覆盖指令导航、点目标导航、物体导航和行人跟随，支持自动评分与多模型对比。

[绕桌到达走廊](./assets/images/projects/sim-nav2-route.png) · [评测任务](./assets/images/projects/sim-benchmark-tasks.png)

</td></tr>
</table>

### 自研 AMR 机器人平台与移动机器人自主导航

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/amr2_field_test_18s.jpg"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/amr2_field_test_18s.jpg"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/amr2_field_test_18s.jpg"><img src="./assets/images/projects/amr2_field_test_18s.jpg" align="left" width="260" alt="自建 AMR2 在实验室转向测试"></picture>](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-amr2.html) **RabbitRobot AMR2** · 差速底盘与实车联调

我装配双轮差速底盘，接入 CAN 驱动和 MID360 激光雷达，完成实车转向测试。Nav2 仅验证了速度指令输出。

[机械与电控](https://lijinghai.github.io/RabbitRobot/#amr2) · [实车联调](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-amr2.html) · [项目记录](https://lijinghai.github.io/#project-4)

</td></tr>
</table>

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/build-front-view.jpg"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/build-front-view.jpg"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/build-front-view.jpg"><img src="./assets/images/projects/build-front-view.jpg" align="left" width="260" alt="自主清扫机器人原型的双边刷、底盘和电控实物"></picture>](https://lijinghai.github.io/projects/sweeper/#validation) **Sweeper** · 自主清扫与覆盖规划

我用 Nav2 分段执行清扫路径，排查转弯时雷达与 TF 的时间偏差。指定场地 46 次小范围实测中，**39 次完成遍历并停车**，7 次失败。

[现场视频](https://lijinghai.github.io/projects/sweeper/#demos) · [调试记录](https://lijinghai.github.io/projects/sweeper/#engineering) · [逐轮结果](https://lijinghai.github.io/projects/sweeper/#validation)

</td></tr>
</table>

### 多传感器融合建图与机器人可视化控制台

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/rtabmap_overview.png"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/rtabmap_overview.png"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/rtabmap_overview.png"><img src="./assets/images/projects/rtabmap_overview.png" align="left" width="260" alt="RTAB-Map 实际运行界面的相机图像、里程计与三维点云"></picture>](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-d435-l1-rtabmap.html) **RTAB-Map** · 激光雷达与 RGB-D 融合建图

我把激光扫描、RGB-D 图像和里程计数据接入 RTAB-Map，生成二维栅格地图和三维点云，并在 RViz 中检查雷达与相机的对齐情况。

[建图实录](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-d435-l1-rtabmap.html) · [D435 与 L1 版本源码](https://github.com/lijinghai/RabbitRobot-D435-L1lidar-RTABMap-ROS2)

</td></tr>
</table>

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/ros2_web_multi_nav.png"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/ros2_web_multi_nav.png"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/ros2_web_multi_nav.png"><img src="./assets/images/projects/ros2_web_multi_nav.png" align="left" width="260" alt="ROS 2 Web 控制台的多点导航地图、路径和状态面板"></picture>](https://github.com/lijinghai/ljh_robot_ros2_web) **ROS 2 Web Console** · 导航监控与调试

我用 rosbridge 开发了导航控制台，可在浏览器中叠加地图、点云和路径，执行多点导航与重定位。单点导航结果已用 RViz 核对。

[界面演示](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ros2-web.html) · [查看源码](https://github.com/lijinghai/ljh_robot_ros2_web)

</td></tr>
</table>

### 具身模型部署与应用

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/robotdog_vln_turn.jpg"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/robotdog_vln_turn.jpg"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/robotdog_vln_turn.jpg"><img src="./assets/images/projects/robotdog_vln_turn.jpg" align="left" width="260" alt="Go2X 四足机器人平台实拍，模型测试仅做影子推理"></picture>](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html) **MiniCPM-RobotTrack** · 跨平台模型部署

我接入 Go2X 的 RGB-D 和里程计数据，18 秒完成 **140 次影子推理**，未发送运动指令。R1 Pro 测试使用 32 帧实拍图像离线回放。

[部署方案](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html#architecture) · [Go2X 实测](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html) · [R1 Pro 回放](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-r1-pro-vln.html#evidence)

</td></tr>
</table>

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="./assets/images/projects/edulite_a3_real_arm_frame.jpg"><source width="92%" media="(max-width: 443px)" srcset="./assets/images/projects/edulite_a3_real_arm_frame.jpg"><source width="94%" media="(max-width: 554px)" srcset="./assets/images/projects/edulite_a3_real_arm_frame.jpg"><img src="./assets/images/projects/edulite_a3_real_arm_frame.jpg" align="left" width="260" alt="EDULITE A3 机械臂联调实拍"></picture>](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-edulite-a3-vla.html) **EDULITE A3 与 OmniHand** · 机械臂与灵巧手

我用 3D 打印件组装机械臂，通过 SocketCAN 接入驱动，用 MoveIt 2 调试运动规划。我还联调了灵巧手，并采集双手操作数据。

[机械臂联调](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-edulite-a3-vla.html) · [灵巧手演示](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-omnihand-2025.html) · [DAS Ego × UMI 数据采集](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ego-umi.html)

</td></tr>
</table>

- **建图与规划**　[HandLiDAR 手持建图](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-handlidar.html) · [CoveragePath 覆盖规划](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-coverage.html)
- **传感器接入**　[Jetson 上的 MPU6050](https://github.com/lijinghai/RabbitRobot-JetsonOrinSuper_MPU6050-ROS2) · [Gemini 335 驱动适配](https://github.com/lijinghai/ljh_Gemini335)
- **开发工具**　[Research Desk 文献工作台](https://github.com/lijinghai/ljh-research-desk) · [个人网站源码](https://github.com/lijinghai/lijinghai.github.io)
- **早期开发**　WarmSearch 失物招领 · [Spring Boot 服务](https://github.com/lijinghai/WarmSearch) · [Vue 管理端](https://github.com/lijinghai/WarmSearch-Web) · [UniApp 客户端](https://github.com/lijinghai/WarmSearch-uniapp)

<p align="center">
  <strong>ROS 2 · Nav2 · Habitat · C++ · Python · PyTorch · Linux</strong><br>
  <strong><a href="https://lijinghai.github.io/">更多实车视频与实验记录 →</a></strong>
</p>

## Find Me

除了 GitHub，你也可以在这些平台找到 RabbitRobot 的公开更新和联系方式。

| 小红书 | 微信 | B站 |
| :---: | :---: | :---: |
| <img src="./assets/images/find-me-xiaohongshu.jpg" alt="小红书：理想主义的焊工日记" width="300" /> | <img src="./assets/images/find-me-wechat.png" alt="微信：理想主义的焊工日记" width="300" /> | <a href="https://space.bilibili.com/1339027047" target="_blank"><img src="./assets/images/find-me-bilibili.jpg" alt="B站：理想主义的焊工日记" width="300" /></a> |
| **理想主义的焊工日记**<br />小红书号：`RabbitRobot2025` | **理想主义的焊工日记**<br />扫码添加我为朋友 | **理想主义的焊工日记**<br /><a href="https://space.bilibili.com/1339027047" target="_blank">UID: 1339027047</a> |
