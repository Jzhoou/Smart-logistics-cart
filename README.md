# 智能物流搬运机器人

**队长｜机电与结构协同设计｜2025.01–2025.04**

- 参与铝板与亚克力双层底盘以及升降、回转、夹爪机构设计。集成 42 步进电机、同步带、直线导轨与舵机，实现物料抓取、转运、放置及码垛。
- 通过三维模型和实物试装排查 PCB、排线与机构之间的干涉。针对底板变形将下层结构改为 5 mm 铝板，并调整电池位置以平衡抓取机构偏载。
- 完成双批次共 6 个物料搬运，获广东省大学生工程实践与创新能力大赛省三等奖。

仓库收录团队 SolidWorks 模型及我负责的 Arduino 下位机控制程序。程序包括任务调度、底盘与执行机构控制，以及与扫码器、串口屏、HWT101 和 OpenMV 的串口通信。

## 仓库目录

```text
Smart-logistics-cart/
├── README.md                 # 项目介绍、目录说明与使用方法
├── 程序/
│   ├── total/                # Arduino 多文件工程
│   │   ├── total.ino         # 主程序入口
│   │   └── 其他 .ino 文件    # 电机、传感器、舵机与通信模块
│   └── openmv.py             # OpenMV 视觉识别程序
└── 模型/                     # SolidWorks 模型、工程图、STEP 与参考图片
```

- [程序目录](程序/)：下位机控制与 OpenMV 视觉源码。
- [建模目录](模型/)：整车装配体、零件和配套机械资料。

## 使用入口

1. 下载完整仓库后，使用 Arduino IDE 打开 [`程序/total/total.ino`](程序/total/total.ino)，同目录的其他 `.ino` 文件共同组成该工程。请保留 `total` 文件夹名与 `total.ino` 主文件名一致。
2. 使用 OpenMV IDE 打开 [`程序/openmv.py`](程序/openmv.py)，按摄像头实际连接配置运行或部署。
3. 使用 SolidWorks 打开 [`模型/总装配体.SLDASM`](模型/总装配体.SLDASM)，保留模型目录及其子目录以便加载配套零件。

## 系统概览

主控程序采用 Arduino 多文件工程组织。`total.ino` 完成外设初始化并串联整车任务；其余 `.ino` 文件按传感、通信、运动和机械动作拆分。OpenMV 端运行 MicroPython 脚本，通过颜色阈值提取色块，把颜色类别与目标偏移量封装为串口数据交给 Arduino。

主要模块包括：

- **Arduino 主控与任务状态流**：接收并校验扫码任务，协调导航、抓取、颜色识别、放置和返回动作。
- **HWT101 姿态反馈**：初始化传感器、解析数据帧并获得航向角，用于若干方向校正动作。
- **OpenMV / MicroPython 视觉**：进行红、绿、蓝目标识别，计算目标相对画面中心的偏移，并与 Arduino 通信。
- **扫码任务解析**：接收形如 `123+321` 的任务字符串，检查颜色编号与分隔符后供两轮任务使用。
- **串口屏交互**：初始化显示页面，并把已接收的任务字符串发送到屏幕显示。
- **舵机与机械爪**：控制物料盘、机械爪伸缩机构和夹爪的预设位置，完成取放动作。
- **步进电机 / 底盘电机命令**：按驱动器协议组装速度、方向、位置、停止和多机同步命令，实现直行、横移、转向及区域间运动。

## 任务流程

整车控制逻辑可以概括为：

1. 小车前往扫码区域，读取并解析任务序列。
2. 前往取料区域，驱动舵机与机械爪抓取物料。
3. 通过 OpenMV 识别物料或目标色环颜色，并读取横纵方向偏差。
4. 按扫码任务指定的红、绿、蓝顺序进行移动、对准与分类处理。
5. 将处理后的物料送往暂存区，执行相应放置动作。
6. 完成一轮后返回取料区继续任务，最终按程序路线返回终点。

程序中的部分动作采用预先编排的路径与时序，视觉偏移和 HWT101 航向角用于特定环节的辅助校正。

## 文件地图

| 文件 | 作用 |
| --- | --- |
| [`程序/total/total.ino`](程序/total/total.ino) | Arduino 工程入口；定义串口、全局状态和整车任务流程 |
| [`程序/total/Motor.ino`](程序/total/Motor.ino) | 底盘电机协议命令、方向动作、区域间路线和姿态/视觉微调 |
| [`程序/total/HWT101.ino`](程序/total/HWT101.ino) | HWT101 初始化、数据帧接收校验与航向角解析 |
| [`程序/total/scan.ino`](程序/total/scan.ino) | 扫码字符串接收、终止符处理与任务数据解析 |
| [`程序/total/screen_Serial.ino`](程序/total/screen_Serial.ino) | 串口屏初始化与任务文本显示 |
| [`程序/total/servo.ino`](程序/total/servo.ino) | 物料盘、伸缩机构和夹爪舵机控制 |
| [`程序/total/Step_catch.ino`](程序/total/Step_catch.ino) | 取放步骤、颜色顺序判断及加工区/暂存区动作编排 |
| [`程序/total/openmv.ino`](程序/total/openmv.ino) | Arduino 端 OpenMV 数据包接收与偏移量解析 |
| [`程序/openmv.py`](程序/openmv.py) | OpenMV 端 MicroPython 颜色识别和串口数据发送 |

## 硬件与软件环境

- Arduino 兼容主控，使用多个硬件串口及 `SoftwareSerial`
- Arduino Servo 库
- HWT101 姿态传感器
- OpenMV 摄像头及其 MicroPython 固件
- 扫码模块、串口屏
- 舵机机械爪、物料盘机构和支持串口命令的电机驱动系统

使用时需先根据实际接线确认各串口、舵机引脚和波特率，再分别部署 Arduino 工程与 `openmv.py`。当前源码保留了车辆联调阶段的动作参数和流程编排，适合结合实车逐段验证，而不应直接视为任意底盘的通用参数。

## 标定说明

代码中的行驶距离、转角、脉冲数、舵机位置、延时、图像 ROI、颜色阈值及视觉中心偏移均依赖原车的机械尺寸、相机安装、光照、电机与驱动器设置。这些数值必须在目标车辆上重新标定。更换底盘、轮胎、减速比、摄像头位置或现场照明后，应从低速和短距离测试开始，逐项确认方向、限位和安全间隙。

## 机械建模文件

[`模型/`](模型/) 保存项目配套的机械建模资料，保留原有文件名与子目录结构。

- `总装配体.SLDASM`：SolidWorks 总装配体；配套零件文件为 `.SLDPRT`，工程图为 `.SLDDRW`。
- `张大头电机/`：电机及驱动外壳的 STEP 模型与配套 PNG 图片。
- `大疆机甲大师DJI RoboMast1(110mm的，实际是100mm)/`：配套麦克纳姆轮模型。

使用 SolidWorks 打开装配体时，请保留完整模型目录，以便查找配套零件。机械建模由团队协作完成，**本人参与了其中的部分工作**。本目录归档项目配套模型，第三方部件模型保留原文件名。

## English summary

I led the team and worked on electromechanical integration and mechanical design, including the two-layer chassis and lift, rotation, and gripper mechanisms. After checking interference in CAD and on the prototype, we switched the lower plate to 5 mm aluminum and repositioned the battery to counterbalance the gripper assembly. The robot transferred six items across two batches and earned third prize in the Guangdong provincial engineering practice and innovation competition. The repository includes team CAD and the Arduino control firmware I developed.

The OpenMV MicroPython script detects red, green, and blue targets and reports classification and image offsets. The Arduino program parses the scanned task, coordinates pickup, color-based handling, temporary storage, and return movements, and controls the servo-driven gripper and motor drivers. Motion distances, angles, pulse counts, servo positions, ROIs, and color thresholds are specific to the original vehicle and require recalibration for other hardware or environments.
