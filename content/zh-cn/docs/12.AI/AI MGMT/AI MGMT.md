---
title: AI MGMT
weight: 1
categories:
  - "[[Categories/AI|AI]]"
subjects:
  - "[[docs/12.AI/AI MGMT/AI MGMT|AI MGMT]]"
---

# 概述

> 参考：
>
> -

# 远程 GPU 调用

**HAMi**

- [GitHub 项目，Project-HAMi/HAMi](https://github.com/Project-HAMi/HAMi)
- **Heterogeneous AI Computing Virtualization Middleware(异构 AI 计算虚拟化中间件，简称 HAMi)** 前身为 `k8s-vGPU-scheduler`，HAMi 帮助平台团队在 Kubernetes 工作负载间共享昂贵的 GPU 及其他 AI 加速器，隔离设备显存和算力，并通过设备感知的调度策略调度 Pod，无需修改应用代码。
- 人话：模型在本地，GPU 算力在远端。
- [公众号 - HAMi社区，HAMi v2.11.0 发布：Remote GPU、AMD GPU 共享、昇腾 ENPU、NUMA Refit 与走向成熟的 Flexible MIG](https://mp.weixin.qq.com/s/Kpl3cjdMub4ZNnRLn4Pp5g)

# 本地推理服务

一套完整的可以在本地运行各种模型并对外提供 WebAPI 的程序

- [llama.cpp](/docs/12.AI/AI%20MGMT/llama.cpp.md)
- [Ollama](#ollama) # 基于 llama.cpp 的封装
- [vLLM](/docs/12.AI/AI%20MGMT/vLLM/vLLM.md)
- LM Studio # 基于 llama.cpp 的闭源封装
    - [GitHub 组织，LM Studio](https://github.com/lmstudio-ai)
    - [官网](https://lmstudio.ai/)
- Jan
- koboldcpp
- ramalama
- etc.

## Ollama

> 参考：
>
> [GitHub 项目，ollama/ollama](https://github.com/ollama/ollama)
> Ollama 模型库: https://ollama.com/library

> [!Attention] 个人感受：该项目不符合开源精神，开源只是获取用户信任的工具，不是承诺。后来还推出来过闭源组件，后来又逐渐转向云上模型。并且，并不是真的运行本地模型。本地自己训练的模型用 ollama 去运行还是比较麻烦的，这么折腾下来不如直接用 llama.cpp

### Ollama 关联文件与配置

**Linux**

****~/.ollama/** #

- **./models/** # 模型储存位置

---

**Windows**

**%LOCALAPPDATA%/Programs/Ollama/** # Ollama 默认安装位置，包括 二进制程序、依赖库、CUDA、etc.

**%LOCALAPPDATA%/Ollama/** # 日志保存位置

- https://docs.ollama.com/troubleshooting 根据官方文档说明，Windows 日志要想落盘，需要使用 `ollama app.exe` 运行托盘程序才会生成。否则只能从标准输入输出查看日志，或者使用 `Start-Process -FilePath "ollama" -ArgumentList "serve" -RedirectStandardOutput "D:\log\ollama\stdout.log" -RedirectStandardError "D:\log\ollama\stderr.log" -NoNewWindow` 重定向日志
- https://github.com/ollama/ollama/pull/11552 有个 pr 想要在命令行增加查看日志的功能很久了还没合并

**%HOMEPATH%/.ollama/** # 模型与配置储存位置

- **./models/** # 模型储存位置。可以使用 `OLLAMA_MODELS` 环境变量定义新的储存位置

**%TEMP%/** # 临时可执行文件

### 生态支持

https://github.com/ollama/ollama/blob/main/README.md#community-integrations

Web 与 Desktop

https://github.com/ollama/ollama/blob/main/README.md#web--desktop

Chrome 插件

- https://github.com/n4ze3m/page-assist

# 其他
## Dify

> 参考：
>
> - [GitHub 项目，langgenius/dify](https://github.com/langgenius/dify)
> - [官网](https://dify.ai/)

Dify 是一个开源的 LLM 应用开发平台。Dify 直观的界面结合了 AI 工作流、RAG 管道、代理功能、模型管理、可观测性特征等。
