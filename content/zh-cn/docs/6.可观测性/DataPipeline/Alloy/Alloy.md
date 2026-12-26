---
title: "Alloy"
weight: 20
categories:
  - "[[Categories/可观测性|可观测性]]"
subjects:
  - "[[docs/6.可观测性/DataPipeline/Alloy/Alloy|Alloy]]"
---

# 概述

> 参考：
>
> - [GitHub 项目，grafana/alloy](https://github.com/grafana/alloy)
> - [官网](https://grafana.com/oss/alloy-opentelemetry-collector/)

Grafana Alloy 是 [OpenTelemetry](/docs/6.可观测性/OpenTelemetry/OpenTelemetry.md) 的 [Collector](/docs/6.可观测性/OpenTelemetry/Collector/Collector.md) 实现。

Promtail 迁移到 Alloy https://grafana.com/docs/alloy/latest/set-up/migrate/from-promtail/

# Alloy 关联文件与配置

https://grafana.com/docs/alloy/latest/configure/

**config.alloy** # 配置文件

# alloy CLI

[官方文档，参考 - CLI](https://grafana.com/docs/alloy/latest/reference/cli/)

https://grafana.com/docs/alloy/latest/reference/cli/run/

**--disable-reporting** # 是否关闭[使用数据的上报](https://grafana.com/docs/alloy/latest/data-collection/)。`默认值: false`
