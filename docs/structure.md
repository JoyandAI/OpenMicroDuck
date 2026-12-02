# OpenMicroDuck 结构说明

> 优化结构版本：**v2**

本仓库内的结构经过修改以适配舵机 **HD1910**，与之结构相同的还有 **HL2909** 舵机。同时优化了部分结构，让它更适合 3D 打印、也更加稳定。

[优化内容 V2](#优化内容-v2)

[优化内容 V1](#优化内容-v1)

## 打印与装配

- 使用 Bambu Studio 直接打印已经摆盘好的 `cad/openmicroduck.3mf` 即可。
- 装配参考文件：`cad/openmicroduck-assembly-opt.stl`。·
- 散件文件：`cad/psrts`。
- BOM 表（含结构件与电器件）：[bom.md](bom.md)

## 结构差异（舵机）

MicroDuck 上使用的舵机大部分要拆掉副舵盘来安装，且使用 XL330舵机，与本仓库兼容的舵机在拆掉副舵盘后有明显的结构差异：

![](assets/structure/xl330-288-rear.png)![](assets/structure/1910-rear.png)

XL330 在拆掉副舵盘后是**凹下去**的，而 HD1910 是**突起的**——本仓库大部分结构变化主要由这一点引起。


## 优化内容 V2

1. 增加到14个轴承，详见[bom.md](bom.md)
1. 所有拧到舵盘的螺丝都改成M2x5。

### 头部

1. 添加风扇散热孔，增加2006小风扇安装位。
![](assets/structure/top-head-opt.png)

1. 摄像机横置。
![](assets/structure/face-v2.png)

1. 添加3225扬声器固定位置.
![](assets/structure/motion_support_v2.png)

### 脖子

加厚，并增加理线槽。

![](assets/structure/neck-opt.png)

### 身体

1. upper_leg_rigidity_plate改钣金结构,1mm厚。
1. trunk_base改钣金结构,1mm厚。
1. 电池背板改成夹住trunk_base板结构（官方原设计）。
![](assets/structure/base-v2.png)
1. yaw2roll增强。
![](assets/structure/hip-yaw-v2.png)

### 脚

脚底改脚贴结构，30mm宽度，1mm厚度，采购、安装方便。
![](assets/structure/foot-opt.png)

## 优化内容 V1

### 头部

- **优化前**：HD1910 的突起部分会与后面的螺丝柱发生干涉（下图）。

![](assets/structure/head-opt.png) - **优化后**：切掉螺丝柱一部分消除干涉，不影响螺丝安装。 ![](assets/structure/head-opt1.png)![](assets/structure/head-opt2.png)

### 下巴

由于 3D 打印精度的缘故，下巴内的 `jaw_soft` 会与 `bottom_head_shell` 摩擦，导致开嘴困难甚至开不了嘴。已将 `jaw_soft` 缩短消除影响。

![](assets/structure/jaw-opt.png)


### 胯部

**优化前**：yaw 部分由两个零件锁定舵机，3D 打印后实测稳定性较差，且不与 HD1910 兼容；连接的螺丝孔位还导致 `trunk_base` 舵机前方不能拧螺丝。

![](assets/structure/yaw-org.png)![](assets/structure/yaw-org1.png)![](assets/structure/yaw-org2.png)

**优化后**：

- yaw 改为一体式，结构简单稳固；
- 为上述 `trunk_base` 的舵机留出拧螺丝的位置。

![](assets/structure/yaw-opt1.png)![](assets/structure/yaw-opt3.png)

### 电池仓


更新电池支架[power_support_battery_opt](/cad/parts/power_support_battery_opt.stl),兼容两种电池夹；
**需要同步更换左右壳才能安装新版电池支架**[left_shell_battery_opt](/cad/parts/left_shell_battery_opt.stl)、[right_shell_battery_opt](/cad/parts/right_shell_battery_opt.stl)

![](/docs/assets/structure/power-support-battery-opt.png)


- 18650电池仓[battery_holder_18650](/cad/parts/V2/battery_holder_18650.stl)

- 21700电池仓[battery_holder_21700](/cad/parts/V2/battery_holder_21700.stl)

### 脚（ankle）

**优化前**：轴承从内部安装，再装到腿部模组上——除非这个部件很软，否则不论是 XL330 还是 HD1910 都很难安装到腿上；且底部是平的，会与舵机干涉，导致脚无法转动。

![](assets/structure/ankle-org.png)

**优化后**：

- 将内部改成圆弧结构，让脚能顺利转动；
- 增加一个弹筋结构：
  1. 让 ankle 更顺利地安装到腿部模组（Leg module）上；
  2. 通过卡扣结构从外侧能更好地安装轴承；
  3. 通过 foot 限位卡扣，极大缩小轴承松脱风险。

![](assets/structure/ankle-opt.png)![](assets/structure/ankle-opt2.png)

### 轮滑（ankle）

**优化前**：原版roller blade适配的是另一板ankle，不适配这一版。轮胎安装到轮毂的难度较大，轮毂安装到roller blade也很大，几乎装不进去。

![](assets/structure/roller-blade.png)

**优化后**：

- 适配现有ankle结构；
- 轮毂更好安装到roller blade上；
- 轮胎相较原版好安装一点。

![](assets/structure/roller-blade-opt.png)