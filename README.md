# Kubez-ansible

`kubez-ansible` 是快速部署 k3s 集群及云原生应用的工具，集群由 k3s（server/agent）承载。

![Build Status][build-url]
[![License][license-image]][license-url]

## 项目介绍

面向 k3s 集群部署定制。

其它部署后端（kubeadm）请使用上游项目：[pixiu-io/kubez-ansible](https://github.com/pixiu-io/kubez-ansible)。

## 配置项

网络插件通过 `/etc/kubez/globals.yml` 的 `cni` 指定，支持 `flannel`、`calico`、`cilium`，默认 `calico`。

## 集群指南

- [单节点集群](docs/install/all-in-one.md)
- [多节点集群](docs/install/multinode.md)
- [扩容](docs/install/expansion.md)
- [销毁](docs/install/destroy.md)

## 学习分享

- [go-learning](https://github.com/caoyingjunz/go-learning)
- [bilibili 视频](https://www.bilibili.com/video/BV1L84y1h7LE/)

## 沟通交流

- 搜索微信号 `yingjuncz`, 备注（github）, 验证通过会加入群聊
- [bilibili](https://space.bilibili.com/3493104248162809?spm_id_from=333.1007.0.0) 技术分享

Copyright 2019 caoyingjun (cao.yingjunz@gmail.com) Apache License 2.0

[build-url]: https://github.com/pixiu-io/kubez-ansible-k3s/actions/workflows/ci.yml/badge.svg
[license-image]: https://img.shields.io/badge/license-Apache%202-4EB1BA.svg
[license-url]: https://www.apache.org/licenses/LICENSE-2.0.html
