---
title: Operations MGMT
weight: 1
categories:
  - "[[Categories/运维|运维]]"
subjects:
  - "[[docs/9.运维/Operations MGMT/Operations MGMT|Operations MGMT]]"
---

# 概述

> 参考：
>
> - [公众号，统一运维平台建设的一些思路和实践](https://mp.weixin.qq.com/s/w9eEhcVw89t2NgZaul48Ag)

构建一站式运维平台的目的是为了提升运维效率。首先是**运维对象要被管理**起来，然后是**监控这些对象**，接着是这些**对象的自动化运维**，最后是所有的运维操作都要有所**规范**。概括起来对应的系统就是 **CMDB、Monitor、AutoFlow、ITSM**，如下图所示

![](https://mmbiz.qpic.cn/sz_mmbiz_png/qI6rweQTemujianDFBdhI7rcA2ndtEkGwXdMtM40Xfln71AHzFtANZt4ibn0KEUFnY5bpYkzpThhlml7N0hKI34g/640?wx_fmt=png&wxfrom=5&wx_lazy=1&wx_co=1)

**CMDB** # **CMDB是运维的基石**，也是运维的权威数据库，权威不仅体现在数据准确，也要求数据唯一，不能在多套系统里维护着同样的运维资源数据，这样数据准确性更难保证。**CMDB的价值体现在数据被消费**，最常见的消费场景就是监控、运维作业的调度执行、ITSM流程类相关的系统。

**AutoFlow** # **AutoFlow(自动化运维平台) 是提升运维效率的利器**。简单来说就是可以把机器上的各种运维操作比如：巡检、日志操作、代码部署、文件传输等等重复的运维任务编排成作业，去调度执行。

**Monitor** # **Montiro(统一监控) 是实现系统和业务连续稳定运行的重要技术保障手段**。业内比较知名的开源解决方案有zabbix和Prometheus，很多企业的实践也是结合了2者。

**ITSM** # **ITSM 对这些系统进行了一个串联，用流程方式规范IT和运维**。 在 ITIL4 的规范和指导下，与 CMDB、Monitor、AutoFlow 高度结合，一同打造一站式运维平台，从公司实际出发，解决流程失误、人员失误，打造贴合的流程工单，提升IT生产力，提供IT新视野，提高IT运维效率。

## ITIL

> 参考：
>
> - [Wiki, ITIL](https://en.wikipedia.org/wiki/ITIL)

**Information Technology Infrastructure Library (信息技术基础设施库，简称 ITIL)** 是 IT 活动的一组实践和框架，例如 IT 服务管理 (ITSM) 和 IT 资产管理 (ITAM)，重点关注使 IT 服务与业务需求保持一致。

# CMDB

![](https://mmbiz.qpic.cn/sz_mmbiz_png/qI6rweQTemujianDFBdhI7rcA2ndtEkGwtuiaE8jBzpicjYQsbHSYErhiavSH1A1S57MSNC3EO4D63E610OVQdoyuQ/640?wx_fmt=png&wxfrom=5&wx_lazy=1&wx_co=1)

**CMDB**是**运维的权威数据库**, 网上对CMDB的建设和落地思路表述各异。其实直接衡量CMDB成功与否标志是其他系统是否愿意消费CMDB，如果是则证明数据是足够权威的。所以CMDB的建设大部分时间可能花在保证数据的正确性上，这个可以通过**自动发现和ITSM的流程**加以保证。比如主机的从购买、上架、系统初始化、应用部署、各种变更、下线、下架等等一个完整的生命周期，都是可以通过ITSM来进行规范的。

由于企业运维需求和场景各异，因此，要实现一个尽可能**通用、灵活、可扩展**的运维资源数据的配置和管理系统，系统必须要满足:

- 运维人员能根据企业的运维场景和需求，自己去构建存储的数据模型，以及模型之间的关系
- 提供丰富的API，尤其是在数据和关系检索要做到通用，便于二次开发
- 用户可以方便的订阅自己关心的数据，有丰富的图表展示
- 数据的自动发现和细粒度的权限控制

基于上述理念，设计并实现了一个CMDB，并开源出来，希望能得到大家的积极反馈，系统将持续不断的改进， 如果您觉得有用处，欢迎在GitHub上点1个小⭐️⭐️。

https://github.com/veops/cmdb

# AutoFlow

![](https://mmbiz.qpic.cn/sz_mmbiz_png/qI6rweQTemujianDFBdhI7rcA2ndtEkGwa6O9ozCYqm1zOriaILMvA5GWzRo05429KekLFxqpNBUbdXsDdPTpLKA/640?wx_fmt=png&wxfrom=5&wx_lazy=1&wx_co=1)

**自动化运维平台**简单概括为对运维对象的任何变更操作都是由该平台来实现的，也即运维作业平台。实现该系统的核心是灵活的**编排运维任务、任务的调度执行**。

首先在系统上可以通过拖拽的方式来编排任务，这个任务节点可能是一个脚本、文件传输、发送邮件等。其次任务的调度执行可以完全关联CMDB来选择执行目标。当然任务执行方式既可以是人工触发也可以是计划任务的方式触发。

# Monitor

![](https://mmbiz.qpic.cn/sz_mmbiz_png/qI6rweQTemujianDFBdhI7rcA2ndtEkGwDicDDkZ1a6B1a2FsZQCE7R5n6X0ibKicTcCc96hbiahicR1KiaK0XuYWv02A/640?wx_fmt=png&wxfrom=5&wx_lazy=1&wx_co=1)

监控是确保系统和业务连续稳定运行的重要技术保障手段，在运维中，监控是不可或缺的功能。

目前，业界知名的开源解决方案很多，如**Zabbix**、**Prometheus**，许多企业在实践中采用了这两者的结合。然而，这些开源监控解决方案在企业实践中一般需要进一步优化和丰富。

首先，单纯的采集、监控带来的收益可能不够明显。为了提升监控的价值，通常需要将监控与企业的配置管理数据库（CMDB）系统进行关联。通过与CMDB系统关联，可以更好地理解监控数据的上下文，从而更准确地识别和解决问题。

数据可视化和报表功能：监控系统应该提供直观的数据可视化和报表功能，以便运维人员能够更好地理解系统的状态和趋势，从而做出更明智的决策。

自动化运维和自愈能力：监控系统可以与自动化运维工具集成，实现自动化的故障诊断和修复。通过自愈能力，可以减少人工干预的需求，提高系统的可靠性和稳定性。

预测性分析和容量规划：监控系统可以通过对历史数据的分析，进行预测性分析和容量规划。这样可以帮助企业更好地预测系统的未来需求，避免资源瓶颈和性能问题。

监控系统最好具备告警管理功能。在大规模告警风暴的情况下，如果没有有效的告警管理，可能会导致大量无效的告警，从而淹没了重要的告警信息。因此，监控系统应该具备灵活的告警策略和管理机制，能够根据实际情况进行智能告警，减少噪音告警的产生，并确保重要的告警能够及时被发现和处理。

总之，监控系统在企业实践中需要与CMDB系统关联，具备告警管理功能，并且可以进一步优化和丰富数据可视化、自动化运维、预测性分析等方面的功能，以提升其价值和效果。

# ITSM

![](https://mmbiz.qpic.cn/sz_mmbiz_png/qI6rweQTemujianDFBdhI7rcA2ndtEkGwXWS4cyiae3tdGKOkVkdibJ6MZsBjR12UpelYIIH6ey96SV8gzj9otHeA/640?wx_fmt=png&wxfrom=5&wx_lazy=1&wx_co=1)

下面是ITSM建设的一些实践方法:

**集中定义精准的、可用的IT服务：** 根据ITIL4，分为服务、事件、问题、变更四大项，满足用户对IT服务的不同需求用户可自定义创建子分类、模板支持针对不同模板的发起权限、编辑权限的用户、部门授权。

**自定义流程：** 满足不同场景。支持并行，支持分支节点，与工单数据联动，支持设置处理时间，支持自定义按钮文案，支持超时设置，支持CMDB联动，新增、更新、删除数据，支持通知设置、自动任务。

**创建表单：** 模板字段配置齐全，灵活易上手。与CMDB联动：数据映射，数据关联；预览实时更新；必填、编辑、可见均可编辑；支持自定义公式

**打造个性化工作台：** 提升工作效率和工单流转速度。已提工单、待办工单一目了然；用户可清晰掌握工单当前状态、快速处理事件；公告消息、通知消息一键直达。

一目了然看到工单所有信息，全方面运转工单。支持多种动作，配有动态流程图，用户知晓概况；工单下可留言，及时沟通；日志留档，记录工单操作日志；关联资源，沉淀知识，正向循环；自动化解决问题，提升服务效率。

# 运维工具最佳实践

介绍：

- OS provisioning：PXE，Cobbler(repository,distritution,profile)

    - PXE:dhcp,tftp,http,ftp

    - dnsmasq:dhcp,dns

- OS Config:系统配置

    - puppet,salstack,func

- Task Excute:任务执行

    - fabric,func,saltstack

- Deployment:部署

    - fabric

## Cobbler

[Cobbler](/docs/9.运维/Cobbler/Cobbler.md)

## Ansible

[Ansible](/docs/9.运维/Ansible/Ansible.md)

## SaltStack

https://github.com/saltstack/salt

## puppet

https://www.puppet.com/

https://github.com/puppetlabs/puppet

## 其他

Go 语言实现的

- 基于 SSH 的
    - https://github.com/skx/deployr
    - https://github.com/melbahja/goph

- 带有 Client 的
  -

# 运维平台最佳实践

https://github.com/openspug/spug # Python。开源运维平台：面向中小型企业设计的轻量级无Agent的自动化运维平台，整合了主机管理、主机批量执行、主机在线终端、文件在线上传下载、应用发布部署、在线任务计划、配置中心、监控、报警等一系列功能。

https://github.com/veops/cmdb #

https://github.com/starsliao/TenSunS # Python，[Node Exporter](/docs/6.可观测性/Metrics/Instrumenting/Node%20Exporter.md) 主机面板作者的产品，基于 Consul 的运维平台，更偏向于 K8S。开源精神不够足，后来也就不积极迭代了

https://github.com/search?q=language%3AGo%20cmdb&type=repositories # Go 语言 CMDB 在 GitHub 的搜索

- https://github.com/TencentBlueKing/bk-cmdb # 蓝鲸智云配置平台(BlueKing CMDB)
- https://github.com/WeBankPartners/we-cmdb # 微众银行运维管理实践的的一套 CMDB
- https://github.com/Duke1616/ecmdb # Go 语言编写。CMDB、工单一体化平台。模块化设计较好
- https://github.com/opsre/AutoOps # Go 语言编写。功能大而全，杂而乱
    - https://space.bilibili.com/450785887/upload/video
- https://github.com/tahopetis/Pustaka # 单 CMDB
- https://github.com/ydcloud-dy/cmdb-server # K8S多集群管理平台、CMDB、CICD后端
    - 最后一次 commit 2024年12月27日

https://github.com/coolxer-studio/zenvis # Java，国人的项目，开源精神不够足。由配置驱动的一整套框架，外部插件实现具体能力。

---

**个人总结**

都可以自定义资产模型、数据模型、等各种模型，建立模型之间的关系。最后产生数据的项目：

- ecmd
- zenvis

> [!Quote] 蓝鲸虽然也是自己建模型这种架子，但是首先 ta 是腾讯的，其次，商业味儿太冲，迭代更是基本没有。

# AI 运维最佳实践

https://github.com/HolmesGPT/holmesgpt # 您的 24/7 待命人工智能代理 - 通过自动关联、调查等更快地解决警报

- https://mp.weixin.qq.com/s/DAOyWiqMh-lJqlnEC9sQtQ
