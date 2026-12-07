# OpenMicroDuck

**从组装第一只鸭子，到训练自己的动作。**

MicroDuck 的复现与学习入口 · 国产舵机适配 · V2 结构优化 · 自训练策略与实机验证

[中文](README.md) · [English](README_en.md)

[开始学习](https://www.makerobots.cn/tutorial/openmicroduck) · [动作与进展](#动作与进展) · [V2 结构](#v2-结构从装配到长期使用) · [运行时与镜像](#运行时与镜像) · [训练自己的动作](#训练自己的动作)

![OpenMicroDuck V2 整机实拍：左侧轮滑鞋版本，右侧橡胶鞋底版本](assets/OpenMicroDuck_V2.jpg)

V2版本整机实拍；下方展示当前 V2 的结构改进。

**约 25 cm · 15 个自由度 · HD-1910 舵机 · Radxa ZERO 3W · 9 个公开模型**

## 我们在做什么

OpenMicroDuck 是基于 Hugging Face / Pollen Robotics **MicroDuck** 的独立社区复现项目，也是从硬件装配、软件运行到强化学习的学习入口。我们把复现过程中验证过的结构、器件、运行时适配与训练经验整理出来，让更多人能够做出自己的双足机器人，并继续开发新动作。

我们的重点是 **降低硬件成本与采购门槛、改善打印和装配体验，以及跑通可复现的训练与 sim2real 流程**。线上教程：[Makerobots · OpenMicroDuck 从入门到实践](https://www.makerobots.cn/tutorial/openmicroduck)。

| 项目 / 资料 | 定位与作用 | 从哪里开始 |
| --- | --- | --- |
| **OpenMicroDuck（本仓库）** | 整机复现入口：CAD、打印件、结构优化、BOM、接线文档与公开模型 | [硬件文档](docs/README.md) · [采购清单](docs/bom.md) · [结构说明](docs/structure.md) |
| **[microduck](https://github.com/JoyandAI/microduck)** | 板载运行时：读取传感器、运行策略、驱动舵机，并连接手柄与控制端 | [源码与说明](https://github.com/JoyandAI/microduck) · [本仓库架构解读](docs/architecture.md) |
| **[microduck_rl](https://github.com/JoyandAI/microduck_rl/tree/develop)** | PC / GPU 上的强化学习训练：仿真、PPO、执行器建模、评估及 ONNX 导出 | [训练与仿真推理](https://github.com/JoyandAI/microduck_rl/blob/develop/docs/02-%E8%AE%AD%E7%BB%83%E4%B8%8E%E4%BB%BF%E7%9C%9F%E6%8E%A8%E7%90%86.md) |
| **Zero Robot HAT / imu_to_servo** | 硬件连接与姿态反馈：HAT 连接主控、舵机及音频外围；IMU 板把身体姿态送入控制环 | [主控与接口](docs/main_controller.md) · [舵机与总线](docs/servo.md) · [imu_to_servo 通讯文档](imu_to_servo-dev-0.4.0.md) |

**上手路线：** [教程](https://www.makerobots.cn/tutorial/openmicroduck) → [采购](docs/bom.md) → [打印装配](docs/structure.md) → [运行镜像](#运行时与镜像) → [部署现有策略](policies/README.md) → [训练新动作](#训练自己的动作)。

## 动作与进展

我们发布的 OpenMD 策略均由团队自行训练，经过多轮结构迭代与实机验证。当前训练仓库公开 **9 份 ONNX 模型（含 2 份教师模型）**；表中把“已发布模型”和实际使用限制一并列出，具体效果可看实机视频。

| 轮滑 · 实机滑行                                                  | 行走 · 正面步态                                                                   |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| ![OpenMicroDuck 穿轮滑鞋实机滑行](assets/demos/roller-skating.gif) | ![OpenMicroDuck 正面行走动作](assets/demos/walk-front.gif)                        |
| [观看完整轮滑视频 ↗](https://www.bilibili.com/video/BV11mk4zVEWt/) | [观看完整行走视频 ↗](https://www.bilibili.com/video/BV1bcxh6PE4x/)                  |
| 起立 / 坐下                                                    | 前滚翻                                                                         |
| ![OpenMicroDuck 实机起立与坐下](assets/demos/sit-stand.gif)       | ![OpenMicroDuck 实机前滚翻](assets/demos/roll-front.gif)                         |
| 摇头晃脑                                                       | 更多实机训练效果                                                                    |
| ![OpenMicroDuck 实机摇头晃脑](assets/demos/head-shake.gif)       | ![OpenMicroDuck 国庆训练效果，点击观看视频](assets/demos/training-highlights-square.jpg) |

| 动作          | 当前状态    | 模型 / 使用说明                                                                                                                                        |
| ----------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **行走 / 站立** | 已发布     | [OpenMD_v2_walk.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_walk.onnx)，V2 VelStand 策略，参考配置的独立 stand 槽位为 none  |
| **快速跑动**    | 已发布     | [OpenMD_v2_fast_run.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_fast_run.onnx)，FastRun 任务策略                   |
| **俯身捡取**    | 已发布     | [OpenMD_v2_ground_pick.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_ground_pick.onnx)，俯身触地；实际抓取取决于物体与接触条件      |
| **左脚踢球**    | 已发布     | [OpenMD_v2_kick_left.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_kick_left.onnx)，左踢策略                         |
| **右脚踢球**    | 已发布     | [OpenMD_v2_kick_right.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_kick_right.onnx)，右踢策略，参考动作时长 0.5 秒          |
| **前滚翻**     | 已发布     | [OpenMD_v2_roulade.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_roulade.onnx)，参考动作时长 1 秒                       |
| **坐下 / 站起** | 已发布     | [OpenMD_v2_sitstand.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_sitstand.onnx)，SitStand 任务策略                  |
| **行走教师模型**  | 已发布     | [OpenMD_v2_walk_teacher.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_walk_teacher.onnx)，Velocity 任务教师模型，供训练参考  |
| **起立教师模型**  | 已发布     | [OpenMD_v2_stand_teacher.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_stand_teacher.onnx)，StandUp 任务教师模型，供训练参考 |
| **轮滑**      | 实机展示已公开 | 可打印替换轮滑鞋；                                                                                                                                        |

模型统一从 **[microduck_rl · develop/policies](https://github.com/JoyandAI/microduck_rl/tree/develop/policies)** 获取；部署参数及模型特性以 [manifest.json](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/manifest.json) 为准，下载后可用 [SHA256SUMS](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/SHA256SUMS) 核对文件。左踢模型在清单中标记为未内置观测归一化，接入时需核对对应处理。结构、舵机、零位及运行时配置需要与模型配套，旧版部署参数不能直接套用到 V2 模型。

## V2 结构：从装配到长期使用

2026-12-04 发布

这些改进来自批量客户验证中的装配、散热、强度与维护需求，重点是让鸭子更容易做出来，也更方便持续使用。完整版本差异、打印与装配细节见 **[结构说明](docs/structure.md)**。

| 优化                | 为什么改                                                               | 结构预览                                                      |
| ----------------- | ------------------------------------------------------------------ | --------------------------------------------------------- |
| **适配 HD-1910 舵机** | 相比进口舵机方案大幅降低成本，性能升级并供货稳定；调整配合结构以适应舵机外形。型号与采购价格见 [BOM](docs/bom.md) | ![HD-1910 舵机背部配合结构](docs/assets/structure/1910-rear.png)  |
| **顶部开口与风扇位**      | 顶壳增加散热孔及 2006 小风扇安装位，改善头部散热条件                                      | ![V2 头部散热孔和风扇安装位](docs/assets/structure/top-head-opt.png) |
| **关键承力处使用金属件**    | 大腿加强板与躯干底板改为 1 mm 铝合金片，重点提升承力部位强度                                  | ![V2 大腿加强板与躯干底板铝合金件](docs/assets/structure/metal-plates.png) |
| **方便安装且稳固的橡胶鞋底**  | 脚底改为适配 30 mm 宽、1 mm 厚脚贴的结构，便于采购、安装和更换                              | ![便于安装脚贴的鞋底结构](docs/assets/structure/foot-opt.png)        |
| **可打印替换的轮滑鞋**     | 适配当前脚踝结构，改善轮毂及轮胎的安装，方便打印、替换和玩法扩展                                   | ![优化后的可打印轮滑鞋](docs/assets/structure/roller-blade-opt.png) |

轮滑鞋改进延续自 V1，和 V2 的散热、钣金与鞋底优化共同组成当前结构方案。更换结构或鞋底会改变质量分布与接触条件，训练和实机验证也需要同步更新。

## 运行时与镜像

`**microduck` 是鸭子的板载运行环境，`microduck_rl` 是训练环境。** 训练在带 CUDA GPU 的电脑上进行，导出的 ONNX 由板载运行时执行；在Radxa ZERO 3W 的 CPU 上运行策略，控制环为 **50 Hz**。

运行时中的 `robotd` 负责电机与策略控制，控制端和手柄通过运行时接口发出指令；相机、音频与网络由配套服务处理。中控使用方法与接口以所安装版本为准：[运行时项目](https://github.com/JoyandAI/microduck) · [系统架构](docs/architecture.md)。

### 镜像下载

镜像用于节省系统和运行环境配置时间。请按硬件版本V1/V2选择，不要与名称相近的其他主板混用。

| 版本                                                                       | 适配硬件 | 更新功能点                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------------ | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **[20261204](https://pan.baidu.com/s/1v2Ji_1iqongJAC5xyXZ_ew?pwd=mux1)** | V2   | 1. 底层版本：双足母镜像更新，robotd、robotctl、padd升级至Pollen0.23.2并完成本机适配，webd同步更新至0.23.2，控制协议对齐官方API 72 2. 配网功能优化：增加冗余设计，防止切换网络、输错密码时之前的网络不能连上的情况下设备失联；8090页面右上角集成8088换网入口 3. 8090端口标定页优化：移除多余功能，避免歧义；进入实体跟随模式3D模型关节可跟随实际鸭子同步运动 4. 8090端口控制页行人跟随逻辑调整：仅进入行走状态后才可以使用 5. 8090端口控制页新增玩法：地图跟随（测试中） 6. 8090端口控制页新增情绪表达玩法：支持开心、好奇、生气、害羞、惊讶、打瞌睡，控制台和小智语音指令均可触发对应动作与叫声 7. 8090端口增加待机按键：开启后，鸭子静止时自动张望、歪头，偶尔打哈欠 8. 8090端口新增诊断与模型页面：查看维护锁状态、速度范围、IMU分钟统计，支持模型文件校验 9. 按实际体验情况，优化电池剩余电量百分比计算比例 |
| **[20261202](https://pan.baidu.com/s/13PMGvhdZKKWLgIlXS8dElA?pwd=di76)** | V2   | 1. 优化配网功能：支持搜索中文 WiFi 名称；密码输入错误时自动回退至上一次连接的网络，同步优化配网页面 UI。 2. 8090 端口新增教程页面。 3. 8090 端口控制页面新增自定义叫声玩法。 4. 8090 端口控制：鸭子短叫同步触发张嘴动作。 5. 8090 端口控制：鸭子长叫同步触发抬头 + 张嘴动作。 6. 8090 端口控制页面新增动作：捡起（不张嘴）、左踢。 7. 摄像头画面方向调整为横屏，横屏模式下画面可铺满全屏；硬件要求：摄像头顺时针旋转 90° 安装，仅带风扇的头壳套件(V2)支持该方案。 8. 新增小智 AI 语音控制动作指令，支持：翻滚、坐下 / 起立、左踢、右踢、捡起、短叫、长叫、前进、后退、左转、右转（需要自行在小智后台添加设备，测试中）。 9. 8090 端口新增行人跟随功能（测试中）。                                                                                    |
| **[20261127](https://pan.baidu.com/s/1gQkW-uEau6MUlXS1OAmokQ?pwd=mimf)** | V1   | 1. 8090端口增加TOF8x8显示 2. 8090端口增加小智AI功能 3. 8090端口鸭子叫改为短叫和长叫 4. 增加控制模式：AP直连模式，户外没有网的情况下，开发板会进入AP模式(该模式下开发板没有网络)，释放一个开头是microduck的热点，手机连接该热点后，手机浏览器打开10.42.0.1:8090页面就可以进入控制台页面 5. 原本视频软件编码改为硬件编码 6. 在8090端口更新显示：系统资源和系统信息，与电池电量在同一个位置 如果连不上小智或者不播报验证码，在ssh终端输入以下命令 `sudo rm -f /opt/duck-xiaozhi/data/config/efuse.json && sudo systemctl restart duck-xiaozhi` 重启后它会按本机 MAC 生成新身份、播自己的验证码，然后正常绑自己账号。                                                                 |
| **[20261124](https://pan.baidu.com/s/1HQJXOpBDvncy6_6_ieOL-Q?pwd=igf4)** | V1   | 更新8090端口上位机的布局(画面全屏显示)；增加剩余电池电量百分比显示、主控板温度显示；标定页面增加3D模型方便看具体是哪个舵机；控制页面增加横屏控制按键进入控制页，方便手机端充当遥控器控制鸭子；增加通过蓝牙找主控板ip的方式                                                                                                                                                                                                                                                                                                                                                 |

烧录后仍需按实际硬件完成配网、舵机与 IMU 标定，并核对策略及配置；镜像不替代整机标定。

## 训练自己的动作

**公开的 OpenMD 模型全部自训练并可重复。** 我们经历了几轮结构迭代，从 HD-1910 执行器适配、仿真物理参数到实机部署持续验证，积累了稳定动作训练与 sim2real 成功经验。训练资料把流程和关键参数公开，帮助你从现成模型走向自己的动作。

| 步骤 | 关键工作 | 指引 |
| --- | --- | --- |
| **1. 对齐真实机器人** | 核对结构版本、质量 / 质心 / 惯量、关节零位、脚底接触与 HD-1910 执行器参数 | [BAM 参数](https://github.com/JoyandAI/microduck_rl/tree/develop/vendor/bam/bam/params/hd1910) |
| **2. 选择 OpenMD 任务训练** | 使用匹配的 MJCF、任务配置与 PPO；记录源码版本、随机种子、配置及检查点 | [训练与仿真推理](https://github.com/JoyandAI/microduck_rl/blob/develop/docs/02-%E8%AE%AD%E7%BB%83%E4%B8%8E%E4%BB%BF%E7%9C%9F%E6%8E%A8%E7%90%86.md) |
| **3. 仿真评估与 ONNX 导出** | 回放候选策略，检查稳定性与动作效果，再导出运行时所需模型 | [训练工程](https://github.com/JoyandAI/microduck_rl/tree/develop) |
| **4. 实机验证并迭代** | 对齐观测顺序、动作倍率、增益与滤波；验证结构、供电和接触条件带来的差异 | [现有模型与部署参数](policies/README.md) · [实机展示](#动作与进展) |

复现某次训练需要当次源码、配置和初始化检查点；已有 ONNX 可用于部署与对照，继续 PPO 训练需要相容的 `.pt` 检查点。当前 VelStand 的复训还涉及教师模型，详见重训指南。**仿真效果、已发布权重和每台实机的最终效果需要分别核对。**

## 交流与共建

欢迎分享装配记录、训练结果、问题与新动作。可以通过 [Issues](https://github.com/JoyandAI/OpenMicroDuck/issues) 反馈，或扫码加入交流群。

<!-- 微信群二维码必须用 HTML img width="50%" 居中，不要改回 Markdown ![]()，否则会按 100% 显示。 -->
<p align="center">
  <img src="assets/wechat_group_qrcode.jpg" width="50%" alt="OpenMicroDuck 微信交流群二维码">
</p>

## 硬件与更多资料

[完整 BOM](docs/bom.md) · [结构与打印](docs/structure.md) · [架构](docs/architecture.md) · [主控](docs/main_controller.md) · [舵机](docs/servo.md)

展开采购清单与研发辅助材料

### BOM

规格、数量、版本差异与结构件清单见 **[docs/bom.md](docs/bom.md)**。

| 器件                | 型号                   | 规格                                          | 数量   | 参考单价和链接                                                                                                                                                                                                                 |
| ----------------- | -------------------- | ------------------------------------------- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 舵机                | **飞特 HD-1910-C001**  | 恒力空心杯舵机，4~8.4V，堵转扭矩 12kg·cm               | 15   | [118](https://item.taobao.com/item.htm?id=1014620157895&mi_id=0000xBjtqiNSYJUq7QGMPpbYwmNEROqnEVZwYJWi5M4hP3Q&skuId=6133422044091&spm=a21n57.shop_search.0.0.18263d65wuqx4I)                                            |
| 主控                | **Radxa ZERO 3W**    | RK3566, 2GB RAM，带WiFi, 无eMMC板, 带排针版         | 1    | [309](https://item.taobao.com/item.htm?id=763812025816&mi_id=0000uT5x0cTXxWeiB08JXVyTWI8UsD7hlB5D9f1engmhabY&spm=tbpc.boughtlist.suborder_itemtitle.1.2b562e8dNOWpmj&skuId=6066053424678)                               |
| SD卡               | MicroSD/TF卡          | 32GB，A1以上                                   | 1    | 60~100                                                                                                                                                                                                                  |
| Zero Robot HAT转接板 |                      | 兼容AMP2.0 3P插口，可接飞特HD1910。扬声器、麦克风插口换成XH-1.25 | 1    | [228](https://item.taobao.com/item.htm?abbucket=0&id=1090876838510&mi_id=0000ZS5hbUuCFijZNBh6Wm1foqfNFOfbMtdJPq5ofUGb8g8&ns=1&skuId=6311561534333&spm=a21xtw.29978516.product_shelf.11.7a1573ecGsriLO&xxc=taobaoSearch) |
| IMU_to_servo转接板   |                      | LSM6DSV16X，带AMP2.0-3P插口，供电转接一体              | 1    | [158](https://item.taobao.com/item.htm?abbucket=0&id=1090873750118&mi_id=0000GbQT_tQe9YyNB1BGCyB_worUMn9XTHC7XOhnoTa6T74&ns=1&skuId=6311743311265&spm=a21xtw.29978516.product_shelf.12.7a1573ecGsriLO&xxc=taobaoSearch) |
| 摄像头模组             | IMX219带FPC排线         | 800万像素                                      | 1    |                                                                                                                                                                                                                         |
| 结构件               | PLA[+TPU] FDM 3D打印   | 有条件的话，脚垫可选用TPU打印或脚底加硅胶垫                     | 1    | -                                                                                                                                                                                                                       |
| 轴承                | 6700K                | 10 x 15 x 3                                 | 3    | [2](https://item.taobao.com/item.htm?id=1084278550250&mi_id=0000IFo09JQwrF2qO5b7uhalH5jN7IxahG44rLmmvDEeCC8&skuId=6303412790720&spm=a21xtw.29978518.0.0&xxc=shop)                                                       |
| 轴承                | ET2216               | 16 x 22 x 4                                 | 11 * | [3.5](https://item.taobao.com/item.htm?id=1084278550250&mi_id=0000IFo09JQwrF2qO5b7uhalH5jN7IxahG44rLmmvDEeCC8&skuId=6303412790721&spm=a21xtw.29978518.0.0&xxc=shop)                                                     |
| 紧固件               | 螺丝                   | M2，M2.3自攻                                        | 若干   |                                                                                                                                                                                                                         |
| 麦克风               | HAT板载硅麦           |                                             | 1    |                                                                                                                                                                                                                         |
| 扬声器               | 3525腔体喇叭             |                                             | 1    |                                                                                                                                                                                                                         |
| 电池                | 7.4V 3500mAh 2S 锂电池组 | 18650 2串，放电倍率2C，XH2.54 2P公头                 | 1    | [48.9](https://item.taobao.com/item.htm?id=585852453584&mi_id=0000zeSmMUkUHskP6x88HRHh6m6PNRO0ZnSVYlrEaGHAW4g&spm=tbpc.boughtlist.suborder_itemtitle.1.34c22e8dbHwgTb)                                                  |

 ET2216 按真正承重、并降低摩擦的关节计 11 只。另外 10 处关节留了轴承位，但没有起到支撑旋转、降低摩擦的作用。若打印件沿用 Pollen 原版结构，并要和原版 Microduck 的结构仿真对齐，可按一整套 14 只轴承采购。

### 研发辅助材料

以下是研发调试材料，不是每台机器人必须的BOM

| 器件         | 型号                         | 规格                            | 数量  | 参考单价和链接 |
| ---------- | -------------------------- | ----------------------------- | --- | ------- |
| 舵机驱动板      | 微雪串口总线舵机驱动板                | TypeC接口                       | 1   |         |
| 舵机电源适配器    | 7.5V舵机电源适配器                | 7.5V6A，DC5.5*2.1插头            | 1   | -       |
| 主控电源适配器    | PD直流电源适配器                  | 用TypeC口的PD电源适配器就可以，确认支持5V2A以上 | 1   | -       |
| 数据线        | USB TypeC->TypeA 或 双头TypeC | 0.5m~1.5m                     | 1   |         |
| MicroHDMI线 | MicroHDMI->HDMI线           | ~1.5m                         | 1   |         |
| 读卡器        | MicroSD卡读卡器                | USB 2.0够用，如果笔记本已经有就不需要了       | 1   |         |

## 整机架构

软件与 Microduck 同一条回路：离线 PPO 训出 ONNX，板上 **50 Hz** 执行，契约 **观测 61 维 → 动作 14 维**。硬件换成可公开打样的国产件；换舵机必须重训，官方 ONNX 不能当即插即用步态。

![OpenMicroDuck 硬件模块（规划）](docs/diagrams/hw-openmicroduck.svg)

选型对照、舵机连线、进程与控制环见 **[docs/README.md](docs/README.md)**（[架构](docs/architecture.md) · [主控](docs/main_controller.md) · [舵机](docs/servo.md)）。

## 路线图

| 里程碑 | 时间        | 目标                     | 进度 |
| --- | --------- | ---------------------- |
| M1  | 2026-09   | 整机组装，RL 行走验证，桌面调试版确定   | 已完成 |
| M2  | 2026-10   | 整机集成版确定，中英双语教程上线       | 已完成 |
| M3  | 2026-11 ~ | 量产版投产，生态放大：技能包、兼容性持续优化 | ID设计进行中 |

开源项目不拼小批量台数，拼的是复现成功率与开发者体验。每个里程碑公开评审，测试数据与问题清单全量开放。

## 如何参与

任何程度的参与都有意义：

1. **关注** —— Star 本仓库，加入社区（Discord / B 站 / 微信群），见证并传播进展
2. **文档** —— 中英双语教程写作、文档翻译
3. **复现** —— 打印、组装，把公差与干涉问题提 Issue；复现数据是开源硬件最硬的通货
4. **创作** —— 技能包、外观二创、训练管线改进
5. **共建** —— 核心模块 PR，进入维护者委员会，共同决定技术方向

贡献指南见 `CONTRIBUTING.md`（待发布）。

## 为什么做这个项目

**让门槛再低一点。** 双足机器人的核心技术并没有想象中遥远，但一套进口舵机动辄数千元、关键结构闭源、教程零散——把太多人挡在了门外。我们把每个环节拆开、验证、用高性价比的国产供应链重新实现，然后把一切公开：主控只要求 RK3566 同级算力，电池组安全、可拆解，结构件一台 3D 打印机就能做出来。

**让生态再大一点。** 我们希望更多供应链厂商参与进来——舵机、主控、电池、3D 打印与注塑结构件。兼容性矩阵公开，任何厂商的同类器件都可以来适配。竞争发生在开放的标准上，受益的是整个生态。

**让创意再多一点。** 一只鸭子能做什么，不该由我们定义。换一个皮肤甚至换一种形态、写一个新技能、改一套步态、接一颗传感器——我们期待看到更多开发者的二创、以及我们根本想象不到的玩法。你创造的不只是一台机器鸭，而是下一个有意思、有价值产品的起点。

## 许可证

| 内容           | 许可证        |
| ------------ | ---------- |
| 硬件图纸、PCB、BOM | CERN-OHL-S |
| 软件栈、训练环境     | Apache-2.0 |
| 教程与文档        | CC BY-SA   |

## 致谢

本项目受 Hugging Face / Pollen Robotics 的 MicroDuck启发，并复用了其公开的训练生态。再次感谢 MicroDuck 团队的开创性工作与开放精神——没有他们，就没有这个项目。OpenMicroDuck 是独立的社区开源项目，与 Hugging Face、Pollen Robotics 无隶属关系。