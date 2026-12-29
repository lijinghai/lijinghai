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
  我搭建移动机器人，研究<strong>长程视觉语言导航（VLN）</strong>与 <strong>Real2Sim</strong>。<br>
  我用 ROS 2 和 Nav2 在真机上部署规划算法，结合实车数据调试和验证。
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
    <a href="https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-amr2.html"><img src="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/amr2_field_test_18s.jpg" width="280" alt="我搭建的 AMR2 双轮差速底盘正在实验室进行转向测试"><br><strong>自建底盘</strong></a><br>
    <strong>AMR2</strong><br>转向实测
  </td>
  <td width="33%" align="center" valign="top">
    <a href="https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo"><picture><source media="(prefers-reduced-motion: no-preference)" srcset="https://lijinghai.github.io/RabbitRobot/images/lightnav0/habitat-preview.gif"><img src="https://lijinghai.github.io/RabbitRobot/images/lightnav0/habitat-poster.jpg" width="280" alt="自建 AMR 在 Habitat 中的仿真导航回放"></picture><br><strong>VLN 仿真</strong></a><br>
    <strong>31.62 米</strong><br>单条路线
  </td>
  <td width="33%" align="center" valign="top">
    <a href="https://lijinghai.github.io/projects/sweeper/#validation"><img src="https://lijinghai.github.io/projects/sweeper/assets/build-front-view.jpg" width="280" alt="Sweeper 指定场地小范围覆盖测试，46 次中 39 次完成遍历并停车"><br><strong>真机部署</strong></a><br>
    <strong>39 / 46</strong><br>实测通过
  </td>
</tr>
</table>

### 长程 VLN 与 Real2Sim

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg"><source width="92%" media="(max-width: 443px)" srcset="https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg"><source width="94%" media="(max-width: 554px)" srcset="https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg"><img src="https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg" align="left" width="260" alt="RabbitNav 平台的 AMR V5.1 实车与 Habitat 仿真车模对照"></picture>](https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg) **Rabbit-RobotNav** · 从实车到仿真

我把自建的 **AMR V5.1** 复刻到 **Habitat**，用仿真车载画面研究机器人如何理解并执行多步导航指令。

[实车与仿真车模对照](https://lijinghai.github.io/RabbitRobot/images/lightnav0/amr-real-to-sim.jpg) · 相关论文待发表

</td></tr>
</table>

<details>
<summary><strong>工程验证</strong> · 底盘、导航与模型部署</summary>

- **[RabbitRobot AMR2](https://lijinghai.github.io/#project-4)**　[装配差速底盘](https://lijinghai.github.io/RabbitRobot/#amr2)，接入 CAN 驱动与 MID360 激光雷达。实车完成转向测试，Nav2 仅验证指令输出。
- **[RabbitNav × LightNav-0](https://lijinghai.github.io/RabbitRobot/projects/rabbitnav-lightnav0.html#demo)**　在 Habitat 复刻自建 AMR V5.1，用画面和局部提示预测航点，在单条仿真路线上按预设条件停车。
- **[Sweeper](https://lijinghai.github.io/projects/sweeper/#demos)**　将框选区域转成分段覆盖任务，[排查转弯时的雷达与 TF 时间偏差](https://lijinghai.github.io/projects/sweeper/#engineering)。指定场地 46 次小范围测试中，39 次完成遍历并停车，[7 次失败](https://lijinghai.github.io/projects/sweeper/#validation)。

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/robotdog_vln_turn.jpg"><source width="92%" media="(max-width: 443px)" srcset="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/robotdog_vln_turn.jpg"><source width="94%" media="(max-width: 554px)" srcset="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/robotdog_vln_turn.jpg"><img src="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/robotdog_vln_turn.jpg" align="left" width="260" alt="Go2X 四足机器人平台实拍，模型测试仅做影子推理"></picture>](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html) **[MiniCPM-RobotTrack](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html#architecture) · 模型部署**

跨机接入 Go2X 的 RGB-D 和里程计，核对时间戳。18 秒完成 140 次影子推理，未发送运动指令。

[Go2X 实测](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-robotdog-vln.html) · [R1 Pro 离线回放 32 帧实拍图像](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-r1-pro-vln.html#evidence)

</td></tr>
</table>

</details>

<details>
<summary><strong>开源与实践</strong> · 调试工具、建图与数据采集</summary>

<table>
<tr><td width="1000" height="159">

[<picture><source width="90%" media="(max-width: 359px)" srcset="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/ros2_web_multi_nav.png"><source width="92%" media="(max-width: 443px)" srcset="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/ros2_web_multi_nav.png"><source width="94%" media="(max-width: 554px)" srcset="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/ros2_web_multi_nav.png"><img src="https://lijinghai.github.io/RabbitRobot/images/rabbitrobot/ros2_web_multi_nav.png" align="left" width="260" alt="ROS 2 Web 控制台的多点导航地图、路径和状态面板"></picture>](https://github.com/lijinghai/ljh_robot_ros2_web) **[ROS 2 Web Console](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ros2-web.html) · 开源调试工具**

在浏览器里叠加地图、点云和路径，支持多点导航与重定位。用 RViz 对照检查单点导航结果。

[界面演示](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ros2-web.html) · [查看源码](https://github.com/lijinghai/ljh_robot_ros2_web)

</td></tr>
</table>

- **操作与数据**　[EDULITE A3 机械臂联调](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-edulite-a3-vla.html) · [OmniHand 灵巧手](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-omnihand-2025.html) · [DAS Ego × UMI 双手操作采集](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-ego-umi.html)
- **建图与规划**　[D435 与 L1 雷达融合建图](https://github.com/lijinghai/RabbitRobot-D435-L1lidar-RTABMap-ROS2) · [HandLiDAR 手持建图](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-handlidar.html) · [CoveragePath 覆盖规划](https://lijinghai.github.io/RabbitRobot/projects/rabbitrobot-coverage.html)
- **传感器接入**　[Jetson 上的 MPU6050](https://github.com/lijinghai/RabbitRobot-JetsonOrinSuper_MPU6050-ROS2) · [Gemini 335 驱动适配](https://github.com/lijinghai/ljh_Gemini335)
- **开发工具**　[Research Desk 文献工作台](https://github.com/lijinghai/ljh-research-desk) · [个人网站源码](https://github.com/lijinghai/lijinghai.github.io)
- **早期开发**　WarmSearch 失物招领 · [Spring Boot 服务](https://github.com/lijinghai/WarmSearch) · [Vue 管理端](https://github.com/lijinghai/WarmSearch-Web) · [UniApp 客户端](https://github.com/lijinghai/WarmSearch-uniapp)

</details>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,pytorch,ros,linux,git,ts,threejs" width="326" alt="Python、C++、PyTorch、ROS、Linux、Git、TypeScript、Three.js"><br>
  <strong><a href="https://lijinghai.github.io/">更多实车视频与实验记录 →</a></strong>
</p>

## Find Me

除了 GitHub，你也可以在这些平台找到 RabbitRobot 的公开更新和联系方式。

| 小红书 | 微信 | B站 |
| :---: | :---: | :---: |
| <img src="./assets/images/find-me-xiaohongshu.jpg" alt="小红书：理想主义的焊工日记" width="300" /> | <img src="./assets/images/find-me-wechat.png" alt="微信：理想主义的焊工日记" width="300" /> | <a href="https://space.bilibili.com/1339027047" target="_blank"><img src="./assets/images/find-me-bilibili.jpg" alt="B站：理想主义的焊工日记" width="300" /></a> |
| **理想主义的焊工日记**<br />小红书号：`RabbitRobot2025` | **理想主义的焊工日记**<br />扫码添加我为朋友 | **理想主义的焊工日记**<br /><a href="https://space.bilibili.com/1339027047" target="_blank">UID: 1339027047</a> |
