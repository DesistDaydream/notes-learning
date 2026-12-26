---
title: MindSpore
created: 2026-05-11T16:49
weight: 70
categories:
  - "[[Categories/AI|AI]]"
subjects:
  - "[[docs/12.AI/科学计算/MindSpore|MindSpore]]"
---

# 概述

> 参考：
>
> - [atomgit 组织，mindspore](https://atomgit.com/mindspore)
> - [官网](https://www.mindspore.cn/)

华为的 **MindSpore(昇思)** 对标 [PyTorch](/docs/12.AI/科学计算/PyTorch.md)

MindSpore 核心作为计算框架运行于 [Computing platform](/docs/12.AI/Computing%20platform/Computing%20platform.md) 之上。MindSpore 是调用特定架构的模型的基础，适配了多种架构的模型及计算平台，让我们可以在各种硬件资源上运行各种架构的模型。

MindSpore 在其核心之上，还构建了丰富的 AI 全栈套件

- **MindSpore NLP** # 连接了 HuggingFace 庞大的模型生态系统和 MindSpore 的硬件加速能力。只需 `import mindnlp`，就可以在**昇腾 NPU**、**NVIDIA GPU** 或 **CPU** 上运行任何 HuggingFace 模型——无需修改代码
- **MindSpore CV** # 基于 MindSpore 开发的，致力于计算机视觉相关技术研发的开源工具箱。它提供大量的计算机视觉领域的经典模型和 SoTA 模型以及它们的预训练权重和训练策略。
- **MindSpore OCR**
- **MindSpore YOLO**

# 安装 MindSpore

https://www.mindspore.cn/install

# MindSpore 生态

![](https://mindspore-website.obs.cn-north-4.myhuaweicloud.com/website-images/master/docs/mindspore/source_zh_cn/features/images/arch_zh.png)
