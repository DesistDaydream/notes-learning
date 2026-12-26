---
title: Docker CLI Plugin
weight: 20
categories:
  - "[[Categories/云原生|云原生]]"
subjects:
  - "[[docs/10.云原生/Containerization implementation/Docker/Docker|Docker]]"
---

# 概述

> 参考：
>
> - https://github.com/docker/cli/issues/1534
>     - 文档在 issue 里？ 2024-06-26 依然没找到官方文档

# 关联文件与配置

- Unix-like OS :
    - `$HOME/.docker/cli-plugins`
    - `/usr/local/lib/docker/cli-plugins` & `/usr/local/libexec/docker/cli-plugins`
    - `/usr/lib/docker/cli-plugins` & `/usr/libexec/docker/cli-plugins`
- On Windows:
    - `%USERPROFILE%\.docker\cli-plugins`
    - `C:\ProgramData\Docker\cli-plugins`
