---
title: qryn
categories:
  - "[[Categories/可观测性|可观测性]]"
subjects:
  - "[[docs/6.可观测性/Logs/Loki/Loki 衍生品/qryn|qryn]]"
---

# 概述

> 参考：
>
> - [GitHub 项目，metrico/qryn](https://github.com/metrico/qryn)
>     - 源项目：<https://github.com/lmangani/cLoki>

qryn 是一个灵活的 Loki 与 Tempo 兼容的 LogQL API，构建在 ClickHouse 之上。

- 内置 [Explore UI](https://github.com/metrico/cloki-view) 和 [LogQL CLI](https://github.com/lmangani/vLogQL) 用于查询数据
- 原生支持 [Grafana](http://docs.grafana.org/features/explore/) 和任何 [LogQL](https://grafana.com/docs/loki/latest/logql/) 客户端，用于 [查询](https://github.com/lmangani/qryn/wiki/LogQL-for-Beginners)、[处理](https://github.com/lmangani/qryn/wiki/LogQL-Supported-Queries)、[摄取](https://github.com/lmangani/qryn/wiki/Inserting-Logs-to-cLoki)、[跟踪](https://github.com/lmangani/qryn/wiki/Tempo-Tracing) 和 [警报](https://github.com/lmangani/qryn/wiki/Ruler---Alerts)
