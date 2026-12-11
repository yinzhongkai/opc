# T-019 第 6 章 TF-A 工程准备与只读 FIP 交接

- 执行人 `book-yocto / yocto-engineer`，2026-12-01。按 [D-021、D-022](../../DECISIONS.md) 和 [T-019 架构交接](../../TASKS.md) 执行。
- OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@e88114beaca2a359ae2686e4d2f1e7186df8b08c`。书稿 `feature/t-019-chapter6-tfa@7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，第 6 章 blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`，文件 SHA-256 `98d1b42056eaf2e142ebfb6f3c8faa5ca8eead23e6fba473c998f5c33cb062fe`。

## 工程和层基线

| 对象 | `tiger` 上的位置及锁定版本 |
|---|---|
| Poky | `/home/oops/workspace/poky`，`scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`，BitBake `2.8.1` |
| meta-tiger | `/home/oops/workspace/meta-tiger`，`feature/t-019-chapter6-tfa@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`，与 `chapter5` 指向一致 |
| meta-arm | `/home/oops/workspace/meta-arm`，官方远端 `https://git.yoctoproject.org/meta-arm` 的 `scarthgap@0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`，两个子层使用同一检出 |
| 隔离开发构建 | `/home/oops/workspace/build-t019-tfa`，`MACHINE=tiger-aarch64`，`DISTRO=poky`。保留共享下载和 sstate 镜像路径，实验配置和构建产物独立 |

在隔离构建内依次注册 `meta-arm-toolchain`、`meta-arm`，两次注册和 `show-layers` 均退出 0。其 collection 为 `arm-toolchain` 和 `meta-arm`，分别依赖 `core` 与 `core arm-toolchain`，两层均声明兼容 `scarthgap`。共享构建已登记的 QEMU `externalsrc` 层只从隔离副本的 `BBLAYERS` 排除。 [meta-arm 官方仓库](https://git.yoctoproject.org/meta-arm/) · [Scarthgap 配方索引](https://layers.openembedded.org/layerindex/recipe/405677/)

```bash
source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build-t019-tfa
bitbake-layers show-layers
bitbake -e trusted-firmware-a
devtool status
```

## 实际配方与隔离匹配

纯上游配方在 `tiger-aarch64` 下退出 1，实际诊断为 `trusted-firmware-a was skipped: incompatible with machine tiger-aarch64 (not in COMPATIBLE_MACHINE)`。隔离构建增加 `conf/t019-tfa-prep.inc`，按 `pn-trusted-firmware-a:tiger-aarch64` 限定兼容，并用候选 `PLAT=tiger` 核对参数。相同查询和 `listtasks` 均退出 0。`02-tiger-prep.selected` 记录如下输入。

| 项目 | 实际展开 |
|---|---|
| 配方 | `meta-arm/recipes-bsp/trusted-firmware-a/trusted-firmware-a_2.10.4.bb`，`PN=trusted-firmware-a`，`PV=2.10.4` |
| 上游 Git | `git.trustedfirmware.org/TF-A/trusted-firmware-a.git`，`lts-v2.10`，`SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813` |
| 已有配方补丁 | `0001-qemu_measured_boot.c-ignore-TPM-error-and-continue-w.patch`。有效 `TFA_MBEDTLS=0`，其额外源码未进入此次配方展开 |
| 工具链依赖 | `virtual/aarch64-poky-linux-gcc`、`dtc-native`、`openssl-native`，`CROSS_COMPILE=aarch64-poky-linux-` |
| 本章候选构建与部署 | `TFA_BUILD_TARGET` 和 `TFA_INSTALL_TARGET` 均为 `bl1 bl2 bl31 fip`，`TFA_DEBUG=1`，`TFA_UBOOT=0`，`TFA_UEFI=0`，`EXTRA_OEMAKE` 含 `PLAT=tiger`、`DEBUG=1`、`NEED_BL33=no` |

上游配方默认构建和安装 `bl1`。候选参数按显式目标逐个调用 make。配方从 `${BUILD_DIR}` 安装对应二进制和可用的 ELF，再把 `/firmware` 内容部署到机型目录。候选的构建位置是 `${B}/tiger/debug`，部署位置是 `/home/oops/workspace/build-t019-tfa/tmp/deploy/images/tiger-aarch64`。正式 `.bbappend`、平台代码、产物清单和解除覆盖后的目标构建由后续集成验证。

## TF-A 源码导出

配方原 Git 地址的分支可达性检查超时。从 TrustedFirmware-A 官方镜像按 SHA-1 获取锁定对象，在 `/home/oops/workspace/build-t019-tfa/t019-tfa-upstream.git` 建立本地取件镜像，分支 `lts-v2.10` 指向锁定提交。隔离配置以 `PREMIRRORS` 指向该镜像，仍用配方原 `SRC_URI`、`SRCBRANCH` 和 `SRCREV_tfa`。挂起的首次取件被终止，生成的临时 workspace 按原样移至 `workspace-interrupted`，核对并恢复首次导出前的 `BBLAYERS` 后重试。 [TF-A 官方镜像的锁定提交](https://github.com/TrustedFirmware-A/trusted-firmware-a/commit/569e16caad976a0684147da1ecc6333fd9b7f813)

```bash
devtool modify trusted-firmware-a /home/oops/workspace/sources/trusted-firmware-a
```

重试退出 0，`devtool status` 列出目标目录，`bitbake -e trusted-firmware-a` 显示 `S` 和 `EXTERNALSRC` 均指向该目录。工作树干净，`devtool-base=569e16caad976a0684147da1ecc6333fd9b7f813`，`devtool` 和 `devtool-patched` 为 `847f6afbe6c993fe16d8f104ec612a73db10a025`。当前机型生效的原有配方补丁正好一笔，其 Git diff 与原配方补丁的稳定 `patch-id` 均为 `3471d32a1b79687f3707c89c48b060b224717c07`。devtool 分开的 `devtool-override-qemuarm64-secureboot` 分支为 `3dd471a4607ce228ec8f8d4de6b7adcd97894508`，保留原状。

当前开发覆盖仅在 `build-t019-tfa/workspace`。后续在持久检出提交实际 tiger 平台改动，再按 D-021 用 `devtool finish trusted-firmware-a /home/oops/workspace/meta-tiger` 交付正式增量并重建。

## 只读 FIP 接口与模型验证

建议为 QEMU 工程师预留 `[0x0A000000, 0x0B000000)` 的 16 MiB 测试窗口。对照当前 tiger patch 和 A-005 的候选布局，该窗口与 1 MiB 启动 ROM、PL011 及附近预留外设、启动 SRAM 候选和 DDR 均无交叠。基址和上限按页对齐，实际读取范围按同一 FIP 文件的长度限制。此地址仍须由模型实现和 TF-A 平台映射共同确认。 [现有平台设计](../A-005-tiger-platform-design.md)

- `-bios` 继续单独输入 raw BL1，由当前模型装到物理地址 `0`。新参数独立接收完整 FIP 原始文件，其首字节对应候选窗口基址。保留普通 minboot 无 FIP 参数的开机行为。指定的 FIP 文件不可读、为空或超出容量时，应有清晰的初始化诊断。
- BL1 和 BL2 的早期平台设置均需映射可读的同一 FIP 范围。TF-A 的 `io_memmap` 根据 `io_block_spec` 读内存，`io_fip` 按 ToC 的文件内偏移和 UUID 找载荷。参考上游的 `FIP_IMAGE_ID` 走 memmap、`BL2_IMAGE_ID` 和 `BL31_IMAGE_ID` 走 FIP。平台需另外为 BL1 可写段、BL2、BL31、参数和页表划分 DDR 区间，并以 ELF/map 核对真实入口、尺寸及生命周期。 [TF-A QEMU 参考 IO](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/plat/qemu/common/qemu_io_storage.c) · [memmap 驱动](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/drivers/io/io_memmap.c)
- FIP 的 ToC 魔数为 `0xAA640001`。BL2 对应 `--tb-fw`，BL31 对应 `--soc-fw`。平台实际启用配置镜像时，FIP 一并包含相应条目。`NEED_BL33=no` 处理打包要求，BL2 平台装载描述也须与无 BL33 的路线一致。验收应观察进入 BL31 早期入口后的明确受控停止点，位置早于依赖 GIC、PSCI 或下一阶段镜像的初始化。 [锁定版 FIP 格式](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/include/tools_share/firmware_image_package.h) · [TF-A 打包目标](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/Makefile)
- 模型优先验证真实映射。用已发布 minboot 做回归，再用同一 TCG 模型读回 FIP 文件有效长度并逐字节比对。覆盖跨页读取、写入后数据不变、宿主复位后读回一致和缺失或非法文件。模型观察数据与随后真实 TF-A 的 BL1 → BL2 → BL31 执行证据分别记录。

### 可直接取用的模型测试样本

同一隔离配置实际执行 `bitbake fiptool-native`，构建退出 0。工具配方版本为 2.10.4，`SRCREV` 与 TF-A 取件一致。可执行文件位于 `/home/oops/workspace/build-t019-tfa/tmp/sysroots-components/x86_64/fiptool-native/usr/bin/fiptool`，SHA-256 为 `a9e1cfcf16ff1e92a26a62c6f627def3895bba302adfd41d3ec8cd37c7b6322f`。

用该工具生成 `/home/oops/workspace/build-t019-tfa/t019-fip-fixture/transport-only.fip`，`create`、`info`、`unpack` 以及两次 `cmp` 均退出 0。样本有 8,584 字节（`0x2188`），SHA-256 为 `3ede04bb687a5a450c147e0aeb1415c57d34009c5b2d49f0f915407e06eba08a`。输入为两份确定性测试字节，仅供介质读回验证。

| 样本条目 | 文件内偏移 | 字节数 | 使用候选基址时的物理地址 |
|---|---:|---:|---:|
| BL2（`--tb-fw`） | `0x88` | `0x1000` | `0x0A000088` |
| BL31（`--soc-fw`） | `0x1088` | `0x1100` | `0x0A001088` |

独立解析核对了 ToC 魔数、尾条目、偏移、包长、载荷字节及候选窗口的区间算术。模型接入后先读回样本，再以真实构建的 BL1/FIP 验证启动链和 BL31 早期受控终点。

## 交接和终态

隔离构建、锁定的 meta-arm、持久 TF-A 源码及传输样本均保留供接续。BitBake 服务已停止。共享 `local.conf`、`bblayers.conf` 和 QEMU 的现有开发覆盖的摘要前后一致。Poky、meta-arm、meta-tiger、持久 QEMU 源码的版本与 Git 工作树对账通过。书稿保持固定版本。

本阶段完成了层注册、配方解析与源码导出、原有补丁对账、native fiptool 构建及 FIP 格式/字节验证。下一位可据样本实现并验证只读介质和 minboot 回归。tiger 平台 patch、正式 `.bbappend`、解除覆盖后的目标固件与 BL31 运行证据待模型交接后完成。

原始目录 `tiger:/home/oops/workspace/build-t019-tfa/t019-prep-evidence`，其中 `commands.txt` 记录执行目录、参数与退出码，编号相同的文件保存原始输出、错误、变量和摘要。归档传回后与虎机端的 SHA-256 一致，为 `47c334afc22957f370b01be7463810e93b29c4500abc24c51c671e83f3e00012`。 [本地原始归档](t019-chapter6-tfa-prep-raw-20261201.tar.gz)
