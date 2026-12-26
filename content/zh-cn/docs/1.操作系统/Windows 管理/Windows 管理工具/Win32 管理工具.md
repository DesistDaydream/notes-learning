---
title: "Win32 管理工具"
created: "2026-09-04T15:01"
weight: 100
categories:
  - "[[Categories/操作系统|操作系统]]"
subjects:
  - "[[docs/1.操作系统/Windows 管理/Windows MGMT|Windows MGMT]]"
---

# 概述

> 参考：
>
> -

# MSConfig

**Microsoft System Configuration(系统配置，简称 msconfig)** 程序可以配置 Windows 的引导方式和启动方式、管理服务、自启动程序、打开一些实用的工具。

自 Windows 10 版本 21H1 以及 Windows Server 21H1 半年频道版本起，WMIC 实用程序已弃用。该实用程序已被 Windows PowerShell for WMI 取代（请参阅第 7 章 — 使用 WMI）。此弃用仅适用于 WMI 命令行 (WMIC) 实用程序； Windows Management Instrumentation (WMI) 本身不受影响。另请参阅我们不再开发的 Windows 10 功能。

# 网络

## netsh

> 参考：
>
> - [官方文档](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh)

### Example

本地监听 1070 端口，让 1070 端口映射到 10.241.105.201 的 70 端口：

```powershell
netsh interface portproxy add v4tov4 listenport=1070 listenaddress=0.0.0.0 connectport=70 connectaddress=10.241.105.201
```

该命令会在注册表中添加 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PortProxy\v4tov4\tcp\0.0.0.0/20022` 条目

使用 `netsh interface portproxy show all` 命令也可以查看

# 链接文件管理

## mklink

> 参考：
>
> - [官方文档](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mklink)

可以使用 PowerShell 内置管理工具中的 [Management](/docs/1.操作系统/Windows%20管理/Windows%20管理工具/PowerShell%20内置管理工具/Management.md) 模块下的 `New-Item -ItemType SymbolicLink` 命令代替 mklink 命令

### Syntax(语法)

**mklink \[\[/d] | \[/h] | \[/j]] \<link> \<target>**

为 target 创建一个名为 link 的链接文件。即 link 是要创建的新文件

### Example

- 创建链接
    - mklink /D C:/Users/DesistDaydream/AppData/Roaming/yuzu E:/emulator/user

# 电源管理

## powercfg

> 参考：
>
> - [官方文档-Windows硬件开发人员，学习-Windows-设计-设备体验-Powercfg 命令行选项](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options)

powercfg 工具可以控制电源计划（也称为电源方案）以使用可用的睡眠状态、控制单个设备的电源状态以及分析系统的常见能效和电池寿命问题。

### Syntax(语法)

**powercfg OPTIONS \[arguments] \[/?]**

OPTIONS

- **/devicequery QueryFlag** # 根据 QueryFlag(查询标志) 列出设备。可用的 QueryFlag 列表如下
    - **all_devices** # 列出所有设备
    - **wake_armed** # 列出可以唤醒系统的设备
- **/deviceenablewake \<DeviceName>** # 指定设备启用唤醒系统功能
- **/devicedisablewake \<DeviceName>** # 指定设备禁用唤醒系统功能
- **/lastwake** # 查看系统最后一次被唤醒的信息

### Example

- 查找可以唤醒电脑的设备
    - powercfg /devicequery wake_armed
- 禁用 NVIDIA USB Type-C Port Policy Controller 这个设备唤醒系统
    - powercfg /devicedisablewake 'NVIDIA USB Type-C Port Policy Controller'

# 系统信息

## msinfo32

这是一个 win32 程序，可以执行文件在 `C:\Windows\System32\` 目录中。

该程序可以通过系统获取并展示计算机的 **硬件信息**、**可用组件**、**软件环境**。

![image.png|800](https://notes-learning.oss-cn-beijing.aliyuncs.com/windows/202401071953915.png)

## wmic

https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/wmic

wmic 是用于 [WMI](/docs/1.操作系统/Windows%20管理/Windows%20Management%20Instrumentation.md) 的命令行工具，但是自 Windows 10 版本 21H1 和 Windows Server 的 21H1 半年频道发布起**弃用**。可以使用 PowerShell 的 Cim 相关 cmdlet 指令代替 wmic。

获取主板信息

```
wmic baseboard get product,Manufacturer,version,serialnumber。
```
