---
title: Ansible 管理
weight: 1
categories:
  - "[[Categories/运维|运维]]"
subjects:
  - "[[docs/9.运维/Ansible/Ansible|Ansible]]"
---


# 实际案例

## 批量关闭/开启虚拟机

```yaml
- name: 获取虚拟机列表
  virt:
    command: list_vms
  register: info
- name: 循环开启虚拟机
  virt:
    name: "{{ item }}"
    command: start
  loop: "{{ info.list_vms }}"
```
