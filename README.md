# qemu-arm-env

轻量、无状态、可复原的 AArch64 虚拟开发环境。

## 架构

```
Host (x86_64)                          Guest (ARM64 / QEMU virt)
┌──────────────────────┐               ┌──────────────────────┐
│  Cross-compile       │   virtio-blk  │  Debian bookworm     │
│  linux/ (submodule)  │──────────────▶│  minbase (~50MB)     │
│                      │               │                      │
│  ./share/            │◀── virtio-9p ─│  /mnt/host/          │
│                      │               │                      │
│  GDB (tcp::26000)    │◀── gdbstub ──▶│  gdbserver / kprobes │
│  ssh -p 2222         │◀── user-net ──│  sshd                │
└──────────────────────┘               └──────────────────────┘
```

## 快速开始

```bash
# 1. 克隆（含内核子模块，~2GB）
git clone --recurse-submodules <repo-url>
cd qemu-arm-env

# 2. 安装宿主机依赖
sudo apt install qemu-system-aarch64 qemu-user-binfmt \
    gcc-aarch64-linux-gnu debootstrap

# 3. 一键构建 + 启动
make all    # 构建内核 + rootfs（首次 ~10min）
make qemu   # 无状态启动
```

## 内核配置

`make build-kernel` 在 `allnoconfig` 基础上合入 `scripts/kernel.config`，并检查每个配置项。
内核内置 IPv4 和 IPv6，支持两个地址族的 nf_tables、连接跟踪和 NAT，保留内核与模块 BTF。
内核也内置 veth 和 Linux 网桥，启动后可直接创建虚拟网卡对和二层网桥。
内核保留 100 Hz 时钟节拍，启用 `CONFIG_HIGH_RES_TIMERS`，用于验证毫秒级等待。
在客户机查看每个在线 CPU 的高精度定时器状态，值为 1 表示已启用。

```bash
awk '/^cpu:/{cpu=$2} /\.hres_active/{print cpu, $NF}' /proc/timer_list
```

需要低精度对照时，可在宿主机用同一镜像临时关闭高精度模式。

```bash
make qemu QEMU_APPEND='root=/dev/vda rw console=ttyAMA0 ip=dhcp highres=off'
```

## Rootfs

Debian bookworm minbase 预装 `nftables`，无需启动防火墙服务即可在客户机中检查规则。
以下命令在独立网络命名空间创建临时表，命令退出后由内核清理。

```bash
unshare --net sh -ec 'nft add table ip smoke && nft list table ip smoke'
unshare --net sh -ec 'ip link set lo up && ping -6 -c 1 ::1 && nft add table ip6 smoke && nft list table ip6 smoke'
```

在客户机中验证 veth 和网桥时，可用以下命令将网卡对的一端接入 `br0`。
输出应包含 `master br0`。命令退出后独立网络命名空间及其设备一起释放。

```bash
unshare --net sh -ec 'ip link add veth0 type veth peer name veth1
ip link add br0 type bridge
ip link set veth0 master br0
ip link set br0 up
ip link set veth0 up
ip link set veth1 up
bridge link show dev veth0 | grep "master br0"'
```

## 典型工作流

```bash
# 9p 共享：宿主机 → VM
cp my-module.ko ./share/
# VM 内
insmod /mnt/host/my-module.ko

# 无状态：重启即还原。需要持久化时：
# 方式一：Ctrl-A c → commit all
# 方式二：make qemu-persist
```

## License

MIT
