# Soft-RoCE 实现 RDMA 通信：从 KVM 环境搭建到通信验证
**概述:** 基于 KVM 创建 Ubuntu 双虚拟机，配置 Soft-RoCE（RXE）环境，完成 RDMA 设备初始化、GID 查询与配置，并使用 ibv_rc_pingpong 验证跨节点 RDMA 通信，梳理 RoCE 通信的基本流程。

## 实验环境准备
- 在 Ubuntu 宿主机上安装 KVM、QEMU 和 Virt-Manager，然后下载 ubuntu 系统的镜像，我的系统是 Ubuntu 24.04.4 LTS，所以下载的是ubuntu-24.04.4-live-server-amd64.iso镜像。
- 创建两台 Ubuntu Server 24.04 虚拟机，分别作为 rdma-server 和 rdma-client，网络默认Default NAT 网络，启用SSH组件，支持使用用户名和密码登入。
- 安装rdma开发工具和依赖库(rdma-core, ibverbs-utils, librdmacm-dev, libibverbs-dev)等等。

## 配置 Soft-RoCE 环境，在 Server 和 Client 两端分别完成下述配置
### 加载 RXE 内核模块。
```bash
sudo modprobe rdma_rxe
```
### 查看虚拟机网络接口
```bash
ip -br addr
```
### 创建 Soft-RoCE 设备，将 RXE 绑定到以太网接口
```bash
# enp1s0 通过ip -br addr命令显示的网卡名称
# 通过以太网模拟一个rdma网卡rxe0
sudo rdma link add rxe0 type rxe netdev enp1s0
```
### 验证输出
```bash
# 如果正常输出，配置正确
rdma link show
ibv_devices
ibv_devinfo -d rxe0
```

## 使用 ibv_rc_pingpong 验证 RDMA 通信
### 使用命令 ibv_devinfo -d rxe0 -v 得到如下内容：
```text
# 命令 ibv_devinfo -d rxe0 -v 输出的最后两行
GID[  0]:		fe80::5054:ff:fe67:c55a, RoCE v2
GID[  1]:		::ffff:192.168.122.7, RoCE v2
```
查看 GID 表，确认 IPv4 映射地址对应的 GID Index，本次实验使用GID Index 1

### 在 Server 端启动监听
```bash
ibv_rc_pingpong -d rxe0 -g 1
# 输出内容
# local address:  LID 0x0000, QPN 0x000011, PSN 0x4cde62, GID ::ffff:192.168.122.7
# remote address: LID 0x0000, QPN 0x000011, PSN 0xa05640, GID ::ffff:192.168.122.22
# 8192000 bytes in 0.04 seconds = 1465.11 Mbit/sec
# 1000 iters in 0.04 seconds = 44.73 usec/iter
```

### 在 Client 端发起连接
```bash
ibv_rc_pingpong -d rxe0 -g 1 192.168.122.7
# 输出内容
# local address:  LID 0x0000, QPN 0x000011, PSN 0xa05640, GID ::ffff:192.168.122.22
# remote address: LID 0x0000, QPN 0x000011, PSN 0x4cde62, GID ::ffff:192.168.122.7
# 8192000 bytes in 0.04 seconds = 1474.51 Mbit/sec
# 1000 iters in 0.04 seconds = 44.45 usec/iter
```
