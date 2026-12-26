---
title: Peripheral
weight: 1
categories:
  - "[[Categories/计算机|计算机]]"
subjects:
  - "[[docs/0.计算机/Peripheral/Peripheral|Peripheral]]"
---

# 概述

> 参考：
>
> - [Wiki, Peripheral](https://en.wikipedia.org/wiki/Peripheral)

**Computer peripherals(计算机外围设备)** 可以根据信息对于计算机的流动方向进行分类:

- **Input device(输入设备)** # e.g.
- **Output device(输出设备)** # e.g. [Computer monitor](/docs/0.计算机/Peripheral/Computer%20monitor.md)

# 鼠标

## 罗技鼠标

在设备管理器中看到 Logitech Cordless Device 驱动异常，无法自动安装。现象为 Logitech 的 Unifying 设备（i.e. 无线接收器）无法被软件识别；但是鼠标还是可以用的。

- https://priesdelly.medium.com/logitech-cordless-device-fix-driver-not-installed-db328b6f6bb2
    - https://www.reddit.com/r/Windows10/comments/5s1m2w/comment/difegn3/?utm_source=share&utm_medium=web2x&context=3
- 在 https://support.logi.com/hc/en-us/articles/360025141274 安装 SetPoint 即可让驱动正常。

## 微动

常见微动品牌

- **Omron(欧姆龙)**

# 键盘

[B 站 - 硬件茶谈，【硬核科普】一个视频了解磁轴，静电容，机械轴，光轴键盘的原理](https://www.bilibili.com/video/BV1y2m6YSEfK)

**配列**

## 轴体

分类

- 薄膜键盘
- 机械键盘
- 光轴键盘
- 静电容键盘
- 磁轴键盘
- 模拟光轴键盘

关键字

**触发点** # 按下按键后，产生信号的位置。该信号会通知键盘连接的设备收到的按键是什么

**键程** # 按键从按下到抬起经过的距离。一个按键的行程由多部分组成

- **触发行程** #
- **抬起行程** #

**线性** #

## 驱动

[这一个网页，驱动了市面上 99% 的键盘。](https://www.bilibili.com/video/BV1nrxF6vEED)

键盘驱动一般是指 PCB 驱动，据说，绝大部分的键盘驱动都是 松翰、荣源、中颖、Witmod、HFD 这几家的。

# 手柄

> 参考：
>
> - [B 站 - Redknot-乔红，用最好的动画为你讲解--游戏摇杆的原理](https://www.bilibili.com/video/BV1Le2ABSEHz)
> - [B 站 - Redknot-乔红，用最好的动画为你讲解--手柄扳机的原理](https://www.bilibili.com/video/BV1rSAnznEoA?spm_id_from=333.1245.0.0)

## 🎮 游戏摇杆的原理 - 来自 Claude 总结的视频字幕

### 一、摇杆的基本机械结构

**关键词：** X轴、Y轴、球面运动、圆销

- 摇杆通过两根互相垂直的转轴（X轴和Y轴）实现二维运动
- 摇杆顶端的运动轨迹在一个**球面**上
- 通过测量两轴的旋转角度，即可确定摇杆顶端在球面上的位置
- X轴和摇杆之间用**圆销**连接（非固定），使摇杆可以在两个方向自由旋转

---

### 二、碳膜电位器（传统方案）

**关键词：** 碳膜电位器、电刷、分压、漂移（Drift）

- 碳膜电位器本质是滑动变阻器，通过测量**电阻/电压变化**来确定旋转角度
- 三个引脚：两侧接输入电压和地，中间引脚测量分压值
- **致命缺陷：** 电刷与碳膜物理接触 → 摩擦 → 磨损 → 产生碳粉 → 阻值不均匀 → **漂移（Drift）**
- 寿命短，重度使用下**2~3个月**可能开始漂移，总寿命约**200万次**

---

### 三、霍尔效应摇杆（进阶方案）

**关键词：** 霍尔效应、霍尔元件、洛伦兹力、无接触、永磁铁

- **霍尔效应（1879年，Edwin Hall）：** 导体中电子受磁场影响发生偏转，在导体两端产生电压，电压大小与磁场强度成正比
- 将永磁铁固定在转轴上，霍尔元件固定在下方，通过检测磁场变化来判断旋转角度
- **优势：** 磁铁与元件**无接触** → 无磨损 → 寿命大幅提升
- **注意：** 强磁场环境（如MRI）会干扰霍尔摇杆

---

### 四、回中机构

**关键词：** 回中、弹簧、活塞结构、摩擦力、回中误差

- 摇杆通过弹簧实现**自动回中**
- 传统活塞结构：回中力是弹簧力的**水平分量**，越接近中心分量越小 → 若摩擦力稍大，回中会**中途卡住**，产生回中误差
- 传统碳膜摇杆回中误差约 **7%**

---

### 五、飞智的创新设计（杠杆结构）

**关键词：** 杠杆结构、滚动摩擦、偏心结构、黄金比例、柔性扁平电缆（FFC）

- 用**杠杆+弧形摇臂**替代活塞结构：
    - 摩擦面只有一处（红圈位置），且为**滚动摩擦**（摩擦力更小）
    - 回中力始终垂直施加在杠杆上，不受摩擦影响，回中更精准
    - 回中误差从 7% 降低至 **5‰**（降低约14倍）
- 偏心底座设计（比例约0.61，接近黄金比例），保证各方向阻尼一致
- 第二个霍尔元件直接装在转轴上，通过**柔性扁平电缆（FFC）**连接主板，无需中继传动，测量更精准
- 寿命达 **2000万次**，是普通碳膜摇杆（200万次）的**10倍**

---

### 六、延迟与连接

**关键词：** 有线、蓝牙、星闪（SparkLink）、延迟

|连接方式|摇杆延迟|
|---|---|
|有线|~3.7ms|
|星闪|~5.7ms|

---

### 核心逻辑链

```text
机械结构（X/Y轴）→ 角度检测（碳膜 → 霍尔）→ 回中机构（活塞 → 杠杆）→ 延迟优化
```

# SAS 卡

SAS 的全称是 **串行附加SCSI**（Serial Attached SCSI）。它是一种用于连接硬盘驱动器、光盘驱动器等设备的接口标准。SAS卡提供了高速、高性能、高可靠性和高灵活性的数据传输解决方案。

# 厂家

ROG、SKN 首先支持网页配置外设

**Cherry(樱桃)**

Cherry(樱桃) 键盘一按 F1 就是静音该如何解决？

使用 `Ctrl + Fn` 即可切换 F1 的作用，其他 F 功能键效果同理

**Dareu(达尔优)**

网页驱动配置: https://dr.dareu.com/

**Rapoo(雷柏)**

网页驱动配置: https://hub.rapoo.cn

**ROG**

网页驱动配置: https://gearlink.asus.com/zh-cn

ROG 是华硕旗下的高端电竞硬件品牌，全名 **Republic of Gamers**。

**第一家**提供网页驱动的厂家

**SKN**

网页驱动配置: https://launcher.skn.net.cn

SKN 是 Keychron 旗下的子品牌。

**VGN**

网页驱动配置: https://hub.vgnlab.com.cn
