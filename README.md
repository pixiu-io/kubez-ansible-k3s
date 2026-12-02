# Kubez-ansible-k3s

`kubez-ansible-k3s` 是快速部署 k3s 集群及云原生应用的工具，集群由 k3s（server/agent）承载。

![Build Status][build-url]
[![License][license-image]][license-url]

## 项目介绍

面向 k3s 集群部署定制。

其它部署后端（kubeadm）请使用上游项目：[pixiu-io/kubez-ansible](https://github.com/pixiu-io/kubez-ansible)。

## 镜像列表

当前构建并推送多架构镜像（amd64 / arm64）：

- `crpi-0ecikjs9ylb2hqyo.cn-hangzhou.personal.cr.aliyuncs.com/pixiu-public/kubez-ansible:v3.0.4-k3s`

## 配置项

网络插件通过 `/etc/kubez/globals.yml` 的 `cni` 指定，支持 `flannel`、`calico`、`cilium`，默认 `calico`。

数据存储由 k3s 自动处理，无需单独部署数据库：

- 单 master / 非 HA：使用 k3s 默认 SQLite，数据文件位于 `/var/lib/rancher/k3s/server/db/state.db`。
- 多 master / HA：使用 k3s 内嵌 etcd。项目会在第一个 master 自动生成 `cluster-init: true`，其他 master 以 server 身份加入，etcd 随 k3s 一起拉起。
- 当前不支持外部 MySQL、PostgreSQL 或外部 etcd。启用 HA 需配置 `enable_kubernetes_ha: "yes"` 和 `kube_vip_address`。

## 学习分享

- [go-learning](https://github.com/caoyingjunz/go-learning)

## 沟通交流

- 搜索微信号 `yingjuncz`, 备注（github）, 验证通过会加入群聊
- [bilibili](https://space.bilibili.com/3493104248162809?spm_id_from=333.1007.0.0) 技术分享

Copyright 2019 caoyingjun (cao.yingjunz@gmail.com) Apache License 2.0

[build-url]: https://github.com/pixiu-io/kubez-ansible-k3s/actions/workflows/ci.yml/badge.svg
[license-image]: https://img.shields.io/badge/license-Apache%202-4EB1BA.svg
[license-url]: https://www.apache.org/licenses/LICENSE-2.0.html
