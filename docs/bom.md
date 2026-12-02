# OpenMicroDuck BOM

> 适用于 OpenMicroDuck 整机装配。结构件与 **HD-1910 / HL-2909** 舵机版本兼容。
> 采购参考价与购买链接见根目录 [README.md](../README.md#bom)，本文不重复。

由于整机集成度比较高，如果完全等所有零配件都 ready，再塞进鸭子离线跑，可能要等待比较长的时间。这里分两个阶段：

- **桌面调试版**：主控和舵机驱动板外置，可由电源适配器供电，主控可接显示屏，舵机可由驱动板直接连 PC，方便调试。
- **整机集成版**：Zero HAT 板和 IMU 转接板完成后，把已调试好的模型和软件部署进机体内，形成完整整机。

结构件打印与装配见 [structure.md](structure.md)。

---

## 共用件

两个版本都要用到的器件。

### 通用电子器件

| 器件 | 型号 | 规格 | 数量 | 备注 |
|------|------|------|------|------|
| 舵机 | 飞特 HD-1910-C001 | 恒力空心杯舵机，4~8.4V，堵转扭矩 12kg·cm | 15 | 换型号必须重训策略 |
| 主控 | Radxa ZERO 3W | RK3566，2GB RAM，带 WiFi，无 eMMC，带排针版 | 1 | 系统装在 MicroSD 上 |
| SD卡 | MicroSD / TF 卡 | 64GB，A2 | 1 | 无 eMMC 时必需 |
| 摄像头模组 | IMX219 | MIPI FPC 排线，500 万像素 | 1 | CSI 接口 |
| 麦克风 | 6mm麦克风 | MX1.25端子线 | — | 使用HAT板上麦克风效果更好 |
| 扬声器 | 3525腔体 | 尺寸：32x25x6.8mm，4Ω3W，MX1.25端子线 | 1 |  |
| 扇热风扇 | 2006扇热风扇 | 尺寸20x20x6.5mm，PH2.0端子，10cm线长 | 1 |  |

### 其他

| 名称 | 型号 | 规格 | 数量 | 备注 |
|------|------|------|------|------|
| 铝散热片 | 15x15x3mm，带背胶 | 铝合金 | 1 | - |
| 铝散热片 | 9x9x3mm，带背胶 | 铝合金 | 1 | - |
| 铝散热片 | 7x7x3mm，带背胶 | 铝合金 | 1 | - |
| 贴材 | PI耐高温胶 | 尺寸：25x65(-0+1)mm | 2 | **摄像机与主控键绝缘&主控与HAT间绝缘** |

### 紧固五金件

| 器件           | 规格                          | 数量 | 备注                     |
| -------------- | ----------------------------- | ---- | ------------------------ |
| M2自攻螺丝     | 盘头M2x5平尾自攻螺丝，加硬，黑色，8.8级   | 81   | 锁舵盘                 |
| M2自攻螺丝     | 盘头M2x8平尾自攻螺丝，加硬，黑色，8.8级   | 49   | 锁舵机                   |
| M2.5自攻螺丝   | 盘头M2.5x6平尾自攻螺丝，加硬，黑色，8.8级 | 11   | 头部内结构固定/可换M2.3           |
| M2自攻螺丝   | 盘头M2x12平尾自攻螺丝，加硬，黑色，8.8级 | 4   | **仅轮滑用**|
| M2扁头自攻螺丝 | -                             | 4    | 舵机自带，不需要另外购买 |
| 10x15x3轴承 | 10 × 15 × 3 mm | 3 | — |
| 16x22x4轴承 | 16 × 22 × 4 mm | 11 | — |
| 6x8x3轴承 | 6 × 8 × 3 mm | 8 | **仅轮滑用** |

### 结构件

V2版3D打印，推荐PLA材料，脚垫可以尝试 TPU-95，已带18650和21700电池快拆支架。

| 部件 | 材料/规格 | 数量 | 模型文件 |
| --- | --- | --- | --- |
| top_head_shell | 3D打印PLA | 1 | [STL](/cad/parts/V2/top_head_shell.stl) |
| bottom_head_shell | 3D打印PLA | 1 | [STL](/cad/parts/V2/bottom_head_shell.stl) |
| face_part | 3D打印PLA | 1 | [STL](/cad/parts/V2/face_part.stl) |
| noenoeil | 3D打印PLA | 1 | [STL](/cad/parts/V2/noenoeil.stl) |
| jaw | 3D打印PLA | 1 | [STL](/cad/parts/V2/jaw.stl) |
| jaw_soft | **3D打印TPU** | 1 | [STL](/cad/parts/V2/jaw_soft.stl) |
| soft_mouth_top | **3D打印TPU** | 1 | [STL](/cad/parts/V2/soft_mouth_top.stl) |
| motor_support | 3D打印PLA | 1 | [STL](/cad/parts/V2/motor_support.stl) |
| yaw_roll_motion | 3D打印PLA | 1 | [STL](/cad/parts/V2/yaw_roll_motion.stl) |
| neck_pitch | 3D打印PLA | 1 | [STL](/cad/parts/V2/neck_pitch.stl) |
| neck | 3D打印PLA | 2 | [STL](/cad/parts/V2/neck.stl) |
| left_shell | 3D打印PLA | 1 | [STL](/cad/parts/V2/left_shell.stl) |
| right_shell | 3D打印PLA | 1 | [STL](/cad/parts/V2/right_shell.stl) |
| yaw2roll | 3D打印PLA | 2 | [STL](/cad/parts/V2/yaw2roll.stl) |
| hip | 3D打印PLA | 2 | [STL](/cad/parts/V2/hip.stl) |
| upper_leg_right | 3D打印PLA | 1 | [STL](/cad/parts/V2/upper_leg_right.stl) |
| upper_leg_left | 3D打印PLA | 1 | [STL](/cad/parts/V2/upper_leg_left.stl) |
| leg | 3D打印PLA | 2 | [STL](/cad/parts/V2/leg.stl) |
| power_support_battery | 3D打印PLA | 1 | [STL](/cad/parts/V2/power_support_battery.stl) |
| battery_holder_18650 | 3D打印PLA | 1 | [STL](/cad/parts/V2/battery_holder_18650.stl) |
| battery_holder_21700 | 3D打印PLA | 1 | [STL](/cad/parts/V2/battery_holder_21700.stl) |
| ankle_left | 3D打印PLA | 1 | [STL](/cad/parts/V2/ankle_left.stl) |
| ankle_right | 3D打印PLA | 1 | [STL](/cad/parts/V2/ankle_right.stl) |
| foot_left | 3D打印PLA | 1 | [STL](/cad/parts/V2/foot_left.stl) |
| foot_right | 3D打印PLA | 1 | [STL](/cad/parts/V2/foot_right.stl) |
| sole_left | 3D打印PLA | 1 | [STL](/cad/parts/V2/sole_left.stl) |
| sole_right | 3D打印PLA | 1 | [STL](/cad/parts/V2/sole_right.stl) |
| 脚垫片 | 1mm厚防滑胶片，带背胶，30mm宽度，87+-1mm长，带防滑纹，硅胶或其他防滑材料 | 2 |
| trunk_base | 铝合金，白色，钣金，1mm | 1 | [DWG](/cad/parts/V2/metal/trunk_base_metal.dwg) |
| upper_leg_rigidity_plate | 铝合金，白色，钣金，1mm | 2 | [DWG](/cad/parts/V2/metal/upper_leg_rigidity_plate.dwg) |



**轮滑优化件**

| 部件 | 材料/规格 | 数量 | 备注 | 模型文件 |
| --- | --- | --- | --- | --- |
| roller blade | 3D打印PLA | 2 | 左右通用 | [STL](/cad/parts/roller/roller%20blade.stl) |
| rim | 3D打印PLA | 4 | - | [STL](/cad/parts/roller/rim.stl) |
| tire | 3D打印PLA | 4 | - | [STL](/cad/parts/roller/tire.stl) |


---

## 不同阶段有差异器件

桌面调试把主控和舵机驱动板留在体外，用现成模组和电源适配器先把控制和策略跑通；整机集成要把电池、所有连接线都放到机器人内部。下面只列**不同**的器件。

### 桌面调试版

| 器件 | 型号 | 规格 | 数量 | 原因 |
|------|------|------|------|------|
| IMU 模组 | LSM6DSV16X 模块 | 支持 I2C 和 SPI | 1 | `IMU_to_servo` 自制板尚未就绪。成品模组可直接挂到主控的 I2C/SPI，先读取陀螺仪和加速度数据用于闭环控制。 |
| 舵机转接线 | PH2.0 转 5264 3P | 先用 1 根 PH2.0 3P 接驳 1 根 5264 3P | 1 | 外置飞特 URT2 口是 5264/AMP-3，HD-1910 是 AMP2.0-3P，中间必须转接。整机HAT上直接预留PH2.0口，不再需要这根线。 |
| 电线 | 特软硅胶线、铁氟龙线 | 约 30 cm | 若干 | 主控、驱动板、舵机都在体外，距离比机内线束长，需要加长线。 |

桌面调试阶段的总线驱动和供电见下文「研发辅助材料」（URT2、舵机适配器、主控 PD 适配器）。它们不是每台整机量产件，但是桌面调试版要把舵机和主控跑起来所必需的。

### 整机集成版

| 器件 | 型号 | 规格 | 数量 | 原因 |
|------|------|------|------|------|
| Zero Robot HAT 转接板 | — | 插在 ZERO 3W 的 40-pin 上 | 1 | 体内需要半双工舵机换向、电池配电、以及 I²C / I²S 外设。URT2 体积和接口都不适合塞进鸭子，HAT 回片后替换外置驱动板。 |
| IMU_to_servo 转接板 | 板载 LSM6DSV16X | 挂在舵机总线上，规划从机 ID 200 | 1 | 整机要对齐官方 50 Hz 契约：IMU 与 15 颗舵机同一趟 `sync_read`，不能再走主控上的裸 I2C 模组。 |
| 电池 | 7.4V 3400mAh 2S 锂电池组 | 18650 2 串，放电倍率 2C，XH2.54 2P 公头 | 1 | 离线整机不再用墙供；经 HAT 给舵机轨和主控配电。桌面调试用适配器，不必等电池组。 |

---

## 研发辅助材料

研发调试用，**不是**每台机器人必须的 BOM。主要服务桌面调试：外置供电、改舵机 ID / 中位校准、给主控接显示器和烧录SD卡。

| 器件 | 型号 | 规格 | 数量 | 备注 |
|------|------|------|------|------|
| 舵机驱动板 | 飞特 URT2 串口总线舵机驱动板 | Type-C 接口 | 1 | 桌面调试的总线入口；可直接连 PC。整机集成后由 HAT 取代。 |
| 舵机电源适配器 | 7.5V 舵机电源适配器 | 7.5V 3A，DC 5.5×2.1 插头，3C 认证 | 1 | 给外置 URT2 / 舵机供电。整机改用电池组供电。 |
| 主控电源适配器 | PD 直流电源适配器 | Type-C PD，确认支持 5V 3A 或 5V 2A | 1 | 主控外置时单独供电。 |
| 数据线 | USB Type-C→Type-A 或双头 Type-C | 0.5m~1.5m | 1 | 刷机、串口、URT2 连 PC。 |
| MicroHDMI 线 | MicroHDMI→HDMI | 约 1.5m | 1 | 桌面调试给主控接显示器；整机不需要。 |
| 读卡器 | MicroSD 卡读卡器 | USB 2.0 即可 | 1 | 笔记本已有读卡器则不必另买。 |

---