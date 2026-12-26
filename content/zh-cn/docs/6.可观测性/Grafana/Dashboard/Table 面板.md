---
title: Table 面板
weight: 20
categories:
  - "[[Categories/可观测性|可观测性]]"
subjects:
  - "[[docs/6.可观测性/Grafana/Grafana|Grafana]]"
---

# 概述

> 参考：
>
> -

Table 面板需要配合 Table 格式

![image.png](https://notes-learning.oss-cn-beijing.aliyuncs.com/pydb2y/1636267921152-4752376b-9ab6-4156-ae67-1aeaf6af76e5.png)

当从 Prometheus 获取了一条 Serie 的数据后，使用 Table 对数据进行格式化，那么就会形成上图所示的样子。这条 serie 的所有标签、时间、值 都会被 Grafana 转换为 [Field(字段)](/docs/6.可观测性/Grafana/Panel(面板)%20 与%20Dashboard(仪表盘)/Panel(面板)%20 配置详解.md 配置详解.md)。

# Panel - 面板配置

# Field - 字段相关配置

# Overrides - 字段替换配置
