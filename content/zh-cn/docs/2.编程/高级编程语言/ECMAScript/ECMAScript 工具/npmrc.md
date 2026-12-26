---
title: npmrc
weight: 2
categories:
  - "[[Categories/编程|编程]]"
subjects:
  - "[[docs/2.编程/高级编程语言/ECMAScript/ECMAScript 工具/NPM|NPM]]"
---

# 概述

> 参考：
>
> - [pnpm 官方文档，配置 - .npmrc](https://pnpm.io/npmrc)

这里面的笔记都以 pnpm 为主。

“rc” 是 “run commands” 的缩写。它的起源可以追溯到 Unix 的祖父母 CTSS。早期的 Unix 使用 “rc” 作为操作系统启动脚本的名称，作为对 CTSS runcom 的致敬。在一些项目中，以 “rc” 结尾的文件通常是配置文件，如 “.eslintrc”、“.npmrc” 等。这些文件包含了程序的运行时配置，如资源配置、运行控制等。

npmrc 的配置优先级从高到低为： 命令行 > 环境变量 > 项目 > 用户 > 全局 > 内置 > 默认值

# Node 模块设定

**store-dir** # 指定存储模块的路径。
