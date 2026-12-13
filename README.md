# kmods for ImmortalWrt r0-fd1d588

为倍控 N100（ImmortalWrt SNAPSHOT `r0-fd1d588`，kernel **6.18.66**）编译两个官方未提供的内核模块。

## 为什么要自己编

这台机器的固件是 ImmortalWrt master 分支某个 commit 的 CI 构建，内核 6.18.66。
官方 `downloads.immortalwrt.org` 的 snapshot 当前是 **6.18.60**，比本机低 6 个小版本，
因此官方 kmods 源的 `kmod-tcp-bbr` / `kmod-it87-wdt` 无法加载（vermagic 不匹配）。

官方 SDK 也是 6.18.60，同样不可用。所以只能从对应 commit 从源码编译。

## 目标模块

| 模块 | 作用 | 依赖符号（已验证导出） |
|---|---|---|
| `kmod-tcp-bbr` | BBR 拥塞控制 | `tcp_register_congestion_control` |
| `kmod-it87-wdt` | IT8625 硬件看门狗 | `watchdog_register_device`、`watchdog_init_timeout` |

## 已验证的前提

- `CONFIG_MODVERSIONS` **未开启** → 不需要 `Module.symvers`
- `CONFIG_MODULE_SIG` **未开启** → 模块无需签名
- `CONFIG_WATCHDOG_CORE=y` → `watchdog.ko` 内建，符号已导出
- vermagic 目标：`6.18.66 SMP mod_unload`
- 源码 commit：`fd1d588c866204832bd7dbefd1c22add17128454`
  （该 commit 的 `target/linux/generic/kernel-6.18` 里 `LINUX_VERSION-6.18 = .66`）

## 使用方法

1. 进入 Actions 页面 → 左侧选 `build-kmods` → 右侧 `Run workflow`
2. `stage` 参数：
   - **`full`**：从零编译（工具链 + 内核 + 模块），约 3–5 小时，**可能超过 6 小时单次上限**
   - **`kmod`**：复用上次 `full` 产出的 `openwrt-built` artifact，只编模块，约 20 分钟
3. 编译完成后下载 artifact：
   - `kmods-6.18.66` → 包含 `tcp_bbr.ko`、`it87_wdt.ko` 及对应 apk
   - `openwrt-built` → 下次 `kmod` 模式用的编译缓存（7 天过期）

**推荐流程**：先跑一次 `full`。如果超时，检查是否已生成 `openwrt-built`；
如果没有，把 workflow 里的 `make -j$(nproc) V=s` 拆成
`make tools/install` → `make toolchain/install` → `make target/linux/compile` 三步分别提交。

## 拿到模块后怎么用

把 `.ko` 传到路由器：

```sh
# 备份原状态
lsmod > /root/modules-before.txt

# 加载 BBR
insmod /root/tcp_bbr.ko
sysctl -w net.ipv4.tcp_congestion_control=bbr
sysctl -n net.ipv4.tcp_congestion_control   # 应显示 bbr

# 加载看门狗
insmod /root/it87_wdt.ko
ls -l /dev/watchdog                          # 应出现设备节点

# 验证失败可立即回退
rmmod tcp_bbr
rmmod it87_wdt
```

**开机自动加载**：把 `.ko` 放进 `/lib/modules/6.18.66/`，然后

```sh
echo tcp_bbr  > /etc/modules.d/60-tcp-bbr
echo it87_wdt > /etc/modules.d/61-it87-wdt
```

## 验证记录

本机（192.168.2.1）实测数据：

```
$ strings /lib/modules/6.18.66/button-hotplug.ko | grep vermagic
vermagic=6.18.66 SMP mod_unload

$ grep -c '__crc_' /lib/modules/6.18.66/*.ko   # 全部为 0
0

$ grep 'watchdog' /lib/modules/6.18.66/modules.builtin
watchdog.ko

$ grep ' T watchdog_register_device$' /proc/kallsyms | wc -l
1
```

## 注意

- 编译产物仅供本机同版本内核使用，vermagic 不匹配会拒绝加载
- 官方 snapshot 升级到 6.18.66 之后，本仓库即可弃用
