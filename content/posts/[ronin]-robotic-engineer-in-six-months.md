---
date: '2026-12-12T16:37:55+08:00'
draft: false
title: 'Robotic Engineer in Six Months'
tags:
  - Hardware
---

@DeRonin_

https://x.com/0xMovez/status/2129225587289890865

@0xMovez

https://x.com/DeRonin_/status/2095180126359105955

## Ronin

**为什么选机器人，而不是 AI 工程**

现在你时间线上人人都是 AI 工程师，问题就在这。子智能体凌晨三点花几分钱就能干完的活，构不成护城河。

机器人恰恰相反，原因在于结构而不是风口：

- 模型已经能工作了，缺的是能把它们装进身体里的人
- 物理世界没法爬虫抓取，必须有人去动真机器才能产出数据
- 夹爪为什么老打滑，Stack Overflow 上没有标准答案
- 机器人摔倒不是能丢给子智能体解决的问题
- 没人能用一个周末克隆你的机器人

AI 工程很挤，机器人很空。

**机器人工程师到底做什么**

很多人听到“机器人工程师”，脑补的是从零设计人形机器人。现实里岗位按方向拆分，你深耕一个，对其余保持能读懂的程度：

- 感知与计算机视觉
- 控制与状态估计
- 运动规划与操作
- 机器人学习
- 嵌入式与固件
- 仿真
- 系统与集成
- 部署与运维

我翻了 Figure 和 Skild 的在招岗位，每一条都反复出现四项要求：

1. **C++ 和 Python 都要会**，不是二选一

2. **真机经验**，只做仿真达不到资深门槛

3. **一个方向够深，其余方向能互通**

4. **把排障单列为一项核心能力**

注意清单里缺了什么：特定学位。所以这份路线图围绕“做出来”而不是“背理论”搭建。保住你现在的收入来源，每天投入 2–3 小时，6 个月就是按这个节奏设计的。



### 第 1 个月：电子基础、工作台与通用工具

**本月目标**：看懂原理图、搭出能工作的电路、出故障时能定位。

几乎所有路线图都跳过这一步直接上 Arduino，所以很多人只会照抄接线图，一坏就束手无策。机器人是少数“bug 可能是线松了、电池掉压了，或电机堵转电流超出稳压器上限”的软件领域；不懂底层电气，你永远查不出来。

1. 电子学基础

你需要掌握欧姆定律、分压器、电容的作用、晶体管如何做开关，以及怎么读原理图。不需要从第一性原理设计运放。先在仿真器里搭，零成本看清接错为什么会翻车；别光看视频不动手。

- [Falstad Circuit Simulator](https://www.falstad.com/circuit/)（免费，浏览器）：带电流动画和实时电压着色，最容易建立直觉。
- [Tinkercad Circuits](https://www.tinkercad.com/circuits)（免费，需账号）：唯一同时提供虚拟面包板、虚拟 Arduino 和虚拟万用表的仿真器。
- [All About Circuits](https://www.google.com/search?kgmid=%2Fg%2F11h1ynbmr_&q=ronin+x贴文+如何六个月成为机器人工程师++原帖找一下+all+about+circuits)（免费）：六卷开源电工教材，视频一笔带过时用来查。
- [Afrotechmods](https://afrotechmods.com/tutorials/)（免费）：短平快、按初/中/高分级的视频。
- [Make: Electronics（第 3 版）](https://www.google.com/search?kgmid=%2Fg%2F11z_745bpc&q=ronin+x贴文+如何六个月成为机器人工程师++原帖找一下+make%3A+electronics（第+3+版）)（$29.99）：通过故意烧器件理解边界，最适合没摸过万用表的人。

**重点**：把欧姆定律和分压算成反射；理解电流消耗与电机堵转为何拉垮单片机；认清电阻、电容、二极管、晶体管、GND、Vcc 符号；上拉/下拉电阻；去耦电容为何每颗芯片都要；LiPo 串数、放电倍率 C 数，以及绝不无人看管充电。

**实操任务**：在 Falstad 搭分压器，手算输出电压再仿真验证；再搭一个逻辑电平驱动 LED 的晶体管开关——后面 3.3V 引脚控大电流负载就是它。

2. 工作台、工具与成本

- **第 0 档（$0）**：Falstad + Tinkercad + All About Circuits，先学欧姆定律和分压再花钱。
- **第 1 档（约 $45–$60）**：入门套件 + 万用表，免焊接，暂不需要烙铁。
- **第 2 档（约 $110–$160）**：加电烙铁、焊锡、斜口钳、剥线钳、助焊支架、洞洞板和常用阻容件。
- **第 3 档（约 $200–$300）**：加可调电源、更好的万用表、吸锡器、收纳盒和小车底盘。

**2026 年 9 月核验价格**：

- [Elegoo UNO R3 Super Starter Kit](https://www.elegoo.com/products/elegoo-uno-r3-super-starter-kit)（$42.99）：性价比最高，带预焊 LCD、电源模块和 22 课 PDF。
- [Elegoo UNO Basic Starter Kit](https://www.elegoo.com/products/elegoo-uno-basic-starter-kit)（$19.99）：预算极紧时的最低门槛。
- [SparkFun Inventor's Kit v4.1.2](https://www.sparkfun.com/sparkfun-inventor-s-kit-v4-1-2.html)（$99.95）：教程最好，5 个项目 16 个电路做到一台小车；买便宜套件也能看它的免费指南。
- [Adafruit 数字万用表 9205B+](https://www.adafruit.com/product/2034)（$17.50）：电压、20A 电流、通断、电阻、电容全齐。
- [Pinecil V2 电烙铁](https://pine64.com/product/pinecil-smart-mini-portable-soldering-iron/)（社区价 $25.99 / 零售 $35.99）：USB-C 供电真温控，兼容 TS100 / Hakko T12 烙铁头。

**采购建议**：速卖通最便宜（常便宜 3–10 倍），但物流 2–6 周且坏件基本无售后；亚马逊贵一点但快，适合第一单；Elegoo 官网区域仓约一周；Adafruit / SparkFun 贵但教程与支持扎实；Seeed / DFRobot 全球发货居中；DigiKey / Mouser 按规格买带原厂手册的器件；Pololu 买电机和驱动最稳。第一单花点溢价几天内开工，弄懂 10k 电阻干嘛用之后再去速卖通囤。

**实操任务**：测电池电压；挑 5 颗电阻测阻值并对照色环；故意弄断一根线，用通断档找出来。这是未来半年最省时间的基本功。

3. 焊接

跳线早晚会松，演示到一半散架的机器人不算作品集。

- [Adafruit 优质焊接指南](https://learn.adafruit.com/adafruit-guide-excellent-soldering)（免费）：含各种虚焊/冷焊实拍图。
- [SparkFun 万用表教程](https://learn.sparkfun.com/tutorials)（免费）：包括烧了保险丝怎么办（你一定会烧）。

**重点**：烙铁头上锡与清洁；加热焊盘与引脚而不是直接怼焊锡；肉眼识别冷焊；先练直插再碰贴片；善用助焊剂。

**实操任务**：给便宜转接板焊排针并逐脚测通断，重复三次；再拆掉重焊一次——乱拆件最容易扯掉焊盘。

\4. Python、终端与 Git

- [哈佛 CS50P](https://cs50.harvard.edu/python/)（免费）：带习题集和结课项目，结构强、容易坚持完。
- [Python for Everybody](https://www.coursera.org/specializations/python)（免费旁听）：觉得 CS50P 陡就选它。
- [MIT Missing Semester](https://missing.csail.mit.edu/)（免费）：Shell、脚本、命令行，机器人开发天天用。
- [Learn Git Branching](https://learngitbranching.js.org/)（免费）：可视化搞懂分支与合并。

**重点**：Python（函数、类、文件读写、JSON、虚拟环境、pip）；终端（`cd`、`ls`、`grep`、环境变量、`ssh`）；Git（`init`、`add`、`commit`、`push`、分支、能复现的 README）。

**实操任务**：从今天起每个项目放 GitHub，README 必须有照片、接线说明，以及一段“什么坏了、我怎么修好的”。

**第 1 个月里程碑**：看图搭面包板；插之前算对电阻；用万用表查短路/断路/坏件；焊出干净直插焊点；终端跑 Python 并推 GitHub；口头讲清电机堵转为什么会重启单片机。



### 第 2 个月：单片机、电机、传感器与第一台会动的机器人

**本月目标**：做出一台能移动、感知环境并自我修正的机器人。

循线小车本质上就是带传感器输入、执行器输出和调参问题的闭环控制——跟人形机器人一回事，只是更小、摔坏更便宜。

1. Arduino

先用 [Arduino](https://www.arduino.cc/) 而不是 ESP32，因为教程几乎全围绕它。

- [Paul McWhorter Arduino 课程](https://toptechboy.com/arduino-lessons/)（免费，100+ 课带作业）
- [Arduino 内置示例](https://docs.arduino.cc/built-in-examples/)（免费）
- [Arduino 官方 Learn 文档](https://docs.arduino.cc/learn/)（免费，当手册查）
- [Arduino Project Hub](https://projecthub.arduino.cc/)（免费，6,000+ 项目）

**重点**：`digitalWrite`、`digitalRead`、`analogRead`、`analogWrite` 与 PWM 本质；中断为何优于轮询；I2C / SPI 接线与查手册找地址；串口调试；用 `millis()` 做非阻塞定时（`delay()` 会毁掉每台机器人）。

**实操任务**：做反应计时器——随机延时亮灯，按键停表，串口打印毫秒数（中断 + 消抖 + 非阻塞定时，15 秒视频就能展示）。

2. ESP32

要 Wi-Fi、蓝牙、双核与更高算力就切 ESP32，还比 Uno 便宜。主买一块 ESP32-S3，再配一块经典 ESP32 跑老代码。

- [Random Nerd Tutorials ESP32 入门](https://randomnerdtutorials.com/getting-started-with-esp32/)（免费，250+ 项目索引）
- [乐鑫 ESP-IDF 编程指南](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/index.html)（免费）
- [乐鑫 Arduino-ESP32 文档](https://docs.espressif.com/projects/arduino-esp32/en/latest/)（免费）
- [DroneBot Workshop ESP32 专栏](https://dronebotworkshop.com/esp32-2/)（免费）

**核验板价**：ESP32-S3-DevKitC-1（Adafruit $15.95）；经典 ESP32（Adafruit $15.00）；Seeed XIAO ESP32-C3（$4.99）；速卖通兼容板常见约 $4–$9（未逐店核验）。

**选型**：求快选 Arduino 框架；要精细管任务、核心、功耗和时序选 ESP-IDF；快速试传感器可用 MicroPython，但别拿它跑平衡环（GC 停顿会打乱周期）。

**实操任务**：用 ESP32 起网页，实时显示传感器读数并用按钮控制舵机，手机同局域网访问。

3. 电机、驱动与执行

- **有刷直流减速电机**：便宜，需 H 桥，不加编码器就没有位置反馈。
- **航模舵机**：内部闭环，约 180° 行程，不往外报状态。
- **总线智能舵机**：可菊花链串联，带位置/速度/电流反馈和 12 位磁编码器，低成本机械臂标配。
- **步进电机**：开环绝对步进，保持力矩大。

资源：[DroneBot L298N 教程](https://dronebotworkshop.com/dc-motors-l298n-h-bridge/)、[SparkFun TB6612FNG 指南](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide/all)、[DroneBot 步进电机教程](https://dronebotworkshop.com/stepper-motors-with-arduino/)、[SimpleFOC 文档](https://docs.simplefoc.com/)。

**核验价格**：Adafruit DRV8833（$5.95）；SparkFun TB6612FNG（$14.77）；Pololu 带编码器减速电机（$19.95/个）；Pololu A4988（$8.95）；FeeTech STS3215 总线舵机（RobotShop $31.71，SO-101 同款）。

**死记一条**：L298N 是过时的双极晶体管 H 桥，压降约 2V、发热费电。看懂教程就行，真做项目换 TB6612FNG 或 DRV8833。

**实操任务**：PWM 五档正反转测速，再接编码器写函数让轮子无论电池电压高低都精确转满一圈。

4. 传感器与读取物理世界

- [Adafruit BNO085 指南](https://learn.adafruit.com/adafruit-9-dof-orientation-imu-fusion-breakout-bno085/overview)（片上融合直接吐四元数）
- [Roger Labbe《Python 卡尔曼与贝叶斯滤波》](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/)（免费 Jupyter Notebook）
- [MathWorks 传感器融合与跟踪](https://www.mathworks.com/videos/series/understanding-sensor-fusion-and-tracking.html)（免费 6 集）

**核验价格**：HC-SR04 超声波（$3.95）；VL53L0X ToF 激光（$14.95）；MPU-6050（$12.95）；BNO085（$29.50）；Pololu 磁编码器对（$8.95）；RPLIDAR C1（DFRobot $69.00）。

**新手提示**：平衡车先写 4 行互补滤波：`angle = a * (angle + gyro * dt) + (1 - a) * accelAngle`（`a ≈ 0.98`），搞懂它何时失效再上卡尔曼。

**实操任务**：IMU 放桌上一动不动，看俯仰角飘移；加上互补滤波看飘移消失。

5. 头两台机器人

- **循线小车**：高配约 \$105（ESP32-S3 + Pololu Romi + TB6612FNG + QTR-8RC）；低配约 $38（ESP32 + 2WD 亚克力底盘 + DRV8833 + 5 路 TCRT5000）。
- **两轮自平衡车**：高配约\$134；低配约 $62。

**本月实操**：循线车先上纯 P，再加 D 看振荡消失，把前后对比拍成视频；然后做平衡车——滤波和循环周期只要错一个就根本站不起来，挫败感本身就是训练。

**第 2 个月里程碑**：分清 PWM 占空比与实际转速；编码器位置闭环；照手册接 I2C 传感器；融合加计与陀螺仪；结合实测现象解释 P/I/D；GitHub 放两台真机与故障复盘。

------

### 第 3 个月：机械设计、CAD 与自制零件

**本月目标**：在 CAD 里建模、制造出来，并且严丝合缝装上去。

1. CAD（选一个深挖）

- [Onshape](https://www.onshape.com/en/) **免费版**：浏览器运行、配合关系贴近真实关节，但所有图纸公开。
- Fusion **个人版**：3 年期可续，非商且年收入 < $1,000，导入导出格式受限。
- [FreeCAD](https://www.freecad.org/)：彻底免费离线，2026 年 3 月发布的 1.1 已真正可用。
- **SOLIDWORKS for Makers**：$48/年，原生文件带水印，商业版打不开。

资源：[Onshape 官方路径](https://learn.onshape.com/learning-paths/onshape-fundamentals-cad)、[30 天学 Fusion](https://productdesignonline.com/learn-autodesk-fusion-360-in-30-days-official-course/)、[MangoJelly FreeCAD](https://www.youtube.com/@MangoJellySolutions)、[Protolabs 3D 打印设计指南](https://www.protolabs.com/resources/design-for-3d-printing-toolkit/)。

**重点**：全约束草图；参数化变量；转动/滑动/固定配合；按手册尺寸画而不是目测；分清 STEP（分享/编辑）与 STL（切片）。

**实操任务**：照舵机图纸画支架，打印试装；第一次大概率装不上，这正是你要学的。

2. 3D 打印

**2026 年 9 月核验机型**：Creality Ender-3 V3 SE（$199）；Bambu Lab A1 mini（$219.99）；Bambu Lab A1（$299.99，256mm 热床）；Creality K1C（$369）；Bambu Lab P1S（$799）。

**耗材**：PLA/PLA+ 做原型与 SO-101（15% 填充、0.2mm 层高，持续受力会蠕变，55–60°C 软化）；PETG 做主力结构件（耐摔、层间结合好，易拉丝）；ABS/ASA 耐热耐户外但无封箱易翘；尼龙做齿轮与走线槽（外包往往比自打省心）；碳纤填充需硬化喷嘴；TPU 做脚垫、防撞条和柔顺夹指。

资源：[OrcaSlicer 校准 Wiki](https://github.com/OrcaSlicer/OrcaSlicer/wiki/Calibration)、[Teaching Tech 校准](https://teachingtechyt.github.io/calibration.html)、[CNC Kitchen](https://www.youtube.com/@CNCKitchen)、间隙公差测试件。没打印机可查 [Fab Labs](https://fablabs.io/labs)、图书馆创客空间、[Craftcloud](https://craftcloud3d.com/)、[JLC3DP](https://jlc3dp.com/)（$1/件起）。

**实操任务**：打公差测试件记下实测间隙，再给 ESP32 设计免胶水卡扣外壳，改到清脆扣紧。

3. 执行器与传动

重点看减速比（速度换力矩）、背隙（软件补不干净的精度杀手）、轴承选型与预紧、同步带/齿轮/直驱取舍，以及便宜舵机塑料齿为何最先崩。参考 [OpenCycloid](https://www.instructables.com/OpenCycloid-3D-printed-Open-Source-Robotic-Actuato/) 打印一个行星或摆线减速器，捏住输出端晃动测背隙并改进。

4. 装一台真机械臂：SO-101

[SO-ARM100 仓库](https://github.com/TheRobotStudio/SO-ARM100)（5 自由度 + 夹爪）：仓库核验 BOM 为主从一对 $229.88、单从动臂 $121.94（不含打印）。现货参考：Seeed 舵机控制套件 $277.99、打印件 $30.99；Robonine 整套 $349.00；WowRobo（OpenELAB）$325.99–$489.99。低价替代：$0 用 MuJoCo 仿真；$50–$80 做 EEZYbotARM MK2；$122 单做 SO-101 从动臂；$199.99 买 Hiwonder xArm 1S。

**实操任务**：组装标定 SO-101 并主从遥操作；再用 TPU 自己设计打印夹指，抓三种不同形状物体。

**第 3 个月里程碑**：全约束建模；报出本机实测配合间隙；面向 FDM 设计；按工况选耗材；用实物演示背隙；展示装好、标定并改装过的机械臂。



### 第 4 个月：ROS 2、仿真与工业级工程方式

**本月目标**：在 ROS 2 里搭机器人、仿真，并完成建图与自主导航。全程不需要真机，也不需要 NVIDIA 显卡。

1. 版本选择与 ROS 1 陷阱

ROS 2 每年 5 月发版，偶数年 LTS 维护 5 年。截至 2026 年 9 月：Lyrical Luth（2026.5–2031.5，Ubuntu 26.04）；Jazzy Jalisco（2024.5–2029.5，Ubuntu 24.04）；Kilted（2026.12 停更，别碰）；Humble（2027.5 停更）。**先装 Jazzy**，教程生态最齐。

ROS 1 已死（Noetic 2025.5.31 停更）。看到 `catkin_make`、`roscore`、`rosrun`、`rospy` 或纯 XML launch 直接关标签页；ROS 2 用 `colcon build`、`ros2 run` 和 Python launch。

2. 核心概念

资源：[ROS 2 官方教程](https://docs.ros.org/en/jazzy/Tutorials.html)、[The Construct](https://www.theconstruct.ai/)、[Edouard Renard Level 1](https://www.udemy.com/course/ros2-for-beginners/)、[Articulated Robotics](https://articulatedrobotics.xyz/tutorials/)、[MOGI-ROS](https://github.com/orgs/MOGI-ROS/repositories)、[Automatic Addison](https://automaticaddison.com/tutorials/)。

**诚实指出一个缺口**：几乎所有教程都把 DDS 和 QoS 讲得很差。“明明在发 topic 却收不到”十有八九是 QoS 不匹配，直接啃官方文档 Concepts 页。

**实操任务**：不接机器人也不开仿真，写多节点系统（自定义 `.msg` / `.srv` + Python launch 传参 + `ros2 bag` 录放）。

3. URDF 与 TF

资源：Articulated Robotics 坐标变换、[Edouard Renard Level 2](https://www.udemy.com/course/ros2-tf-urdf-rviz-gazebo/)、[官方 URDF 教程](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher-cpp.html)。

避坑：分清 `joint_state_publisher` 与 `robot_state_publisher`；别漏惯性矩阵（否则 Gazebo 里直接炸飞或穿地）；别漏雷达到底盘的静态 TF；第一天就用 `xacro`。

**实操任务**：别抄 TurtleBot，自己用 `xacro` 建差速底盘 + 传感器立柱 + 二自由度云台，区分视觉与碰撞几何体，RViz 看 TF 树。

4. 仿真

Gazebo Classic 已于 2025 年 1 月停更，Ignition 已改回 Gazebo（`ign` 变 `gz`）。版本必须对齐：Humble–Fortress、Jazzy–Harmonic、Kilted–Ionic、Lyrical–Jetty。

先学 [Gazebo](https://gazebosim.org/docs/latest/getstarted/)；做强化学习或足式去 [MuJoCo](https://mujoco.readthedocs.io/en/stable/overview.html)（CPU 友好）；只有手头满足最低配置（RTX 4080、16GB 显存；A100/H100 无 RT Core 不支持）且确有需求再碰 [Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/6.0.0/installation/requirements.html)。跳过已停更的 PyBullet，先观望 Genesis。

5. `ros2_control`

看 [ros2_control 文档](https://control.ros.org/rolling/index.html) 与 [Articulated Robotics 真机迁移](https://articulatedrobotics.xyz/tutorials/mobile-robot/applications/ros2_control-real/)。给模型加 `<ros2_control>`、配差速控制器，再写带进度反馈和取消功能的定距行驶 Action Server。

6. SLAM 与导航

用 [Nav2](https://docs.nav2.org/rolling/getting_started/index.html)、[SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)、[RTAB-Map](https://github.com/introlab/rtabmap_ros)。重点分清建图与纯定位模式；建图重影多半是里程计烂而不是算法烂；调代价地图膨胀半径；读懂行为树。硬件三档：\$0 纯仿真；​\$250–\$450 DIY（RPLIDAR C1 + 树莓派 + 编码器底盘）；\$300–​\$535 成品（Hiwonder MentorPi M1 $299.99 起，Waveshare UGV Rover ROS 2 \$534.99）。

**第 4 个月里程碑**：Python/C++ 写节点；`xacro` 建模；Gazebo 挂雷达和相机；配通 `ros2_control`；建图并 Nav2 自主导航；排查坏掉的 TF 树。

------

### 第 5 个月：让机器人真正跑起来的数学

**本月目标**：理解并亲手实现底层控制、运动学与三维感知。

- **PID**：[Brian Douglas PID](https://www.mathworks.com/videos/series/understanding-pid-control.html)、[控制课程](https://www.youtube.com/@BrianBDouglas/playlists)、[免费教材](https://engineeringmedia.com/books)、[Steve Brunton Control Bootcamp](https://www.youtube.com/playlist?list=PLMrJAkhIeNNR20Mz-VpzgfQs5zrYi085m)、[Åström & Murray](https://fbswiki.org/wiki/index.php/Feedback_Systems:_An_Introduction_for_Scientists_and_Engineers)。重点抓积分饱和、微分放大噪声、重力补偿 vs 积分、前馈。在平衡车上对比 P、PD、PID+前馈，存 CSV 画阶跃响应。
- **状态空间、LQR、MPC**：[MathWorks MPC](https://www.mathworks.com/videos/series/understanding-model-predictive-control.html) 与 [MIT Underactuated Robotics](https://underactuated.csail.mit.edu/index.html)。用 Python 在倒立摆小车仿真里对比 LQR 和手调 PID 的抗扰表现。
- **运动学与动力学**：[Modern Robotics](https://hades.mech.northwestern.edu/index.php/modern_Robotics)（旋量与指数积，比 DH 更干净）、[Coursera 专项](https://www.coursera.org/specializations/modernrobotics)、[Robotics Toolbox](https://github.com/petercorke/robotics-toolbox-python)、[QUT Robot Academy](https://robotacademy.net.au/)。手算 SO-101 正运动学并校验，写数值逆解，去奇异位形附近感受“少了一个自由度”。
- **感知与视觉**：[OpenCV Bootcamp](https://courses.opencv.org/courses/course-v1:OpenCV+Bootcamp+CV0/about)、相机标定教程、[Cyrill Stachniss](https://www.uni-bonn.de/en/university/about-the-university/we-are-uni-bonn/cyrill_stachniss)、[Open3D 点云](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html)。打印棋盘格标定真相机，算彩色物体 3D 坐标，挪一盏灯让它失效再修好。
- **操作与 MoveIt 2**：[MoveIt 2 入门](https://moveit.picknik.ai/main/doc/tutorials/getting_started/getting_started.html)、[MoveIt Task Constructor](https://moveit.picknik.ai/main/doc/tutorials/pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.html)、[MIT Robotic Manipulation](https://manipulation.csail.mit.edu/)、[Contact-GraspNet](https://github.com/NVlabs/contact_graspnet)。做无碰撞抓取放置，再故意堵死唯一路径观察规划器怎么失败。

**第 5 个月里程碑**：按数据调 PID；写状态空间与 LQR；手算 FK + 数值 IK；现场指出奇异点；标定相机做像素到 3D；MoveIt 2 无碰撞抓取。

------

### 第 6 个月：机器人学习、选方向与求职

上半场：现代机器人学习

1. **LeRobot**：[文档](https://huggingface.co/docs/lerobot/index)、[仓库](https://github.com/huggingface/lerobot)、[免费课程](https://huggingface.co/learn/robotics-course/unit0/1)、[SO-101 指南](https://huggingface.co/docs/lerobot/so101)。流程就是遥操作—采集—训练—部署。先用 ACT（动作分块优于单步预测），再看 Diffusion Policy（12 项任务平均提升 46.9%）。录 50 条抓方块训 ACT，大概率只成一半；针对失败场景补 50 条重训，把前后成功率写进 README。
2. **VLA 模型**：[openpi](https://github.com/Physical-Intelligence/openpi)（\(\pi _{0}\) / \(\pi_0\text{-FAST}\) / \(\pi _{0.5}\)，Apache 2.0，跨本体不保证）；[OpenVLA](https://openvla.github.io/)（7B，97 万条轨迹）；[GR00T N1.7](https://github.com/Nvidia/Isaac-GR00T)（代码 Apache 2.0、权重走 NVIDIA Open Model License，推理需 16GB+ 显存）；[SmolVLA](https://huggingface.co/lerobot/smolvla_base)（轻量化，适合在 SO-101 微调）；RT-2 无公开权重，读论文即可。
3. **强化学习**：[MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground)（带 Colab，入门最顺）、[Isaac Lab](https://github.com/isaac-sim/IsaacLab)（需 RTX 显卡）、[UC Berkeley CS 285](https://www2.eecs.berkeley.edu/Courses/CS285/)。改奖励函数观察四足步态变化。

下半场：定方向、作品集与面试

三条主线选一条深耕：**机器人学习与具身 AI**（天花板最高、竞争最猛，自采数据集最值钱）；**自主移动机器人**（岗位最多，ROS 2 / Nav2 / SLAM / 感知 / C++）；**嵌入式、机电与系统集成**（最快上岗，66% 的机器人项目因认证延期，功能安全很吃香）。

- **高信号**：带实测指标和迭代排障提交记录的 GitHub；真机可靠性数据；LeRobot Hub 公开数据集；给 ROS 2 / Nav2 / MoveIt / Isaac Lab / LeRobot 提过贡献；端到端系统集成。
- **红牌**：还停在 ROS 1；经不起三次追问；纯深度学习不懂运动学和本体；拿结课证书充数。
- **面试**：LeetCode 预测力远不如软件岗。准备 IK、PID、卡尔曼、SLAM、RRT、C++ vs Python 取舍，以及仿真排障与故障复盘；可刷 [Glassdoor 1,721 道真题](https://www.glassdoor.com/Interview/robotics-engineer-interview-questions-SRCH_KO0,17.htm)。找人按你的代码连续深挖 20 分钟，答不到第三层就别放简历。

------

### 结语：6 个月后现实能到哪

说实话：6 个月成不了资深机器人工程师（资深通常指 5 年以上真机实时系统落地）。你能做到的是从电气层一路打通到策略层，做出能动、能排障、有实测记录的实物——足以进场，进去之后才会复利。

**需求真相**：资本很猛——Crunchbase 口径 2026 上半年 Physical AI 融资 $474 亿（521 笔），窄口径机器人截至 6 月底 $188 亿；Neura $14 亿、Skild $14 亿、Apptronik $5.2 亿、Figure 投后估值 $390 亿。但招聘滞后于资本：A3 统计 2026 上半年北美机器人订单按台数只涨 2.0%；IFR 统计 2024 美国装机降 9%；BLS 对相关职业增速预测是 1%–2%，不是自媒体瞎编的 10%。岗位池也比软件小得多，但门槛对无学位者异常友好（3,113 条招聘里占比最高的自动化与机器人技术员占 20.3%，O*NET 显示其中 68% 副学士或证书即可）。

**薪酬参考**：美国 O*NET/BLS 中位数 $122,930；初级约 $80k–$100k，中级 $120k–$165k，常规资深 $160k–$230k；前沿公司更高（Figure 在招 Helix 机器人学习岗基本工资 $200k–$400k，感知 $200k–$350k；基础模型专家猎头口径总包 $280k–$475k，重度依赖股权）。美国以外：德国中位总包约 €70,000、瑞士约 CHF 95,000、英国底薪 £32,000–£50,000、印度约 ₹653,000。外包：Upwork 常见 $30–$50/小时；机器人工作站里本体平均只占 25%，其余 75% 是工程、安全与集成。无经验入口：遥操作采集均价 $28.24/小时（Figure 标 $25–$35/小时），技术员中位数 $73,900，但多在高生活成本城市、现场体力消耗大。

最后只留三条：做出来，别光看；把失败和排查写下来；没觉得“完全准备好”就先投、先干。每天专注两小时，六个月足够改变你的手和脑子。去做个能动的东西吧。