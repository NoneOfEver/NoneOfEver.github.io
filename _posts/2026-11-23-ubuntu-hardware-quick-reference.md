---
title: "Ubuntu 新机配置速查"
description: "A first-login checklist for inspecting an Ubuntu server or onboard NUC."
lang: "zh-CN"
permalink: "/blog/ubuntu-hardware-quick-reference/"
---

刚拿到一台 Ubuntu 服务器或机载 NUC，可以先通过 SSH 或本地终端盘点系统版本、CPU、内存、磁盘和 GPU。这些检查只读取信息，适合在安装依赖或部署服务前执行。

## 1. 系统版本和整机型号

```bash
cat /etc/os-release
uname -r
uname -m
hostname
```

- `/etc/os-release` 的 `PRETTY_NAME` 显示 Ubuntu 发行版及版本，例如 Ubuntu 24.04 LTS。
- `uname -r` 显示当前运行的内核版本。排查网卡或 GPU 驱动时，内核版本也值得记录。
- `uname -m` 显示架构。下载预编译软件时，`x86_64` 通常对应 `amd64`，`aarch64` 对应 `arm64`。

在提供 DMI 信息的设备上，可以查询厂商和产品型号：

```bash
cat /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name
```

虚拟机里可能显示虚拟平台的型号，部分设备也没有这两个文件。

## 2. CPU

```bash
lscpu
nproc
```

在 `lscpu` 的输出里先看 `Model name`（CPU 型号）和 `CPU(s)`（逻辑 CPU 数量）。在常见的单路 NUC 上，`Core(s) per socket` 是物理核心数，`Thread(s) per core` 显示每核线程数。运行在虚拟机时，这些字段反映来宾系统看到的 CPU 拓扑。

`nproc` 给出当前进程可用的处理器数量，适合用作确定编译并行度的参考。

## 3. 内存

```bash
free -h
```

看 `Mem:` 行的 `total` 和 `available`，分别是系统可管理的内存总量和预计可供新程序使用的内存。Linux 会用空闲内存做缓存，所以即使 `free` 较低，也可以先根据 `available` 判断余量。`Swap:` 行显示交换空间的总量和用量。

如果需要进一步确认内存条容量、插槽和配置速率，并且机器上有 `dmidecode`，可以读取固件报告的信息：

```bash
sudo dmidecode -t memory
```

## 4. 存储

```bash
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS,MODEL
df -h /
df -h
```

- `lsblk` 用于查看磁盘型号、容量、分区、文件系统和挂载点。结合 `TYPE` 和树状缩进可以看出整块盘与各分区的关系。
- `df -h /` 查看根文件系统的剩余空间，重点看 `Avail` 和 `Use%`。如果数据另挂在 `/data`，可以用 `df -h /data` 确认该路径实际落在哪个文件系统，再核对挂载点是否符合预期。
- `df -h` 用于浏览所有已挂载文件系统的用量。新机即使装了多块盘，也要结合 `lsblk` 确认哪些分区已挂载。

## 5. GPU 和驱动

```bash
lspci -nnk | grep -iEA3 'VGA compatible controller|3D controller|Display controller'
```

这条命令列出 PCI 上的显示设备，可用于查看常见的 Intel 核显、AMD GPU 和 NVIDIA GPU。`Kernel driver in use` 显示当前绑定的内核驱动，`Kernel modules` 列出可能支持该设备的模块。极简系统若缺少 `lspci`，它由 `pciutils` 软件包提供。

如果有 NVIDIA GPU 且系统提供 `nvidia-smi`，可进一步查看驱动是否能访问显卡，以及显存和利用率：

```bash
nvidia-smi
```

其中的 `CUDA Version` 表示驱动支持的最高 CUDA 版本。若要查看本机 CUDA Toolkit 中编译器的版本，可在配置好 `nvcc` 后运行 `nvcc --version`。

## 6. 网口和 IP 地址

```bash
ip -br link
ip -br addr
ip route show default
```

对于有多个网口的机载 NUC，可以用前两条命令核对接口名、链路状态和 IP 地址，再用第三条确认 IPv4 默认路由走哪个接口。机载设备直连网口可以只有本地网段地址，由另一张网卡承担对外连接。

继续配置机载环境时，可参考 [机载NUC配置]({{ '/blog/onboard-nuc-setup/' | relative_url }})。
