# T-019 第 6 章显式层依赖与启动复验

记录人 `book-yocto / yocto-engineer`，2026-12-01。按 T-019 的用户确认、§6.1～§6.5 新结构安排和 D-021、D-022 执行。

## 固定版本与工程差异

| 对象 | 版本 |
| --- | --- |
| OPC 起点 | `feature/book-yocto/t-019-chapter6-tfa@adaa6351fb23e67823fd3119d451c0153a0c5e66` |
| 冻结书稿 | `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b`。正文 blob `3c0bea7b752dc047f41fc3e0d30225f8592017d5`，文件 SHA-256 `af43fbfd6973a7607e12177019c1da794446e8b621116d646c00e26d1969bfba` |
| meta-tiger | `tiger:/home/oops/workspace/meta-tiger`，`feature/t-019-chapter6-tfa` 从 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 到 `088da20243af61d24016c86a25262f56394cd826`。`main` 为 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` |
| Poky / BitBake | `scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`，BitBake 2.8.1 |
| meta-arm | `scarthgap@0a4b911d9fd63ab29c4532a907fae3282dbdcfe4` |
| TF-A / QEMU 参考检出 | 持久 TF-A `d9bce9bf95d134bdc5c94cad93df5d6578254685`，QEMU 模型 `77e4e217d1e9444fdef89f16402486535104806d` |

`conf/layer.conf` 以 `LAYERDEPENDS_meta-tiger = "core meta-arm"` 声明依赖，并移除 TF-A 的 `BBFILES_DYNAMIC` 条目。追加文件与补丁子目录原样移到 `recipes-bsp/trusted-firmware-a/`。Git 识别为两次 100% 移动；分别对账移动前后 SHA-256。

| 新位置（相对 `meta-tiger`） | 移动前后均为 |
| --- | --- |
| `recipes-bsp/trusted-firmware-a/trusted-firmware-a_2.10.4.bbappend` | `72207d5212b0ca47033c9ea36ae4226b0f1fd32a60feac4b94cf930dd8e266e9` |
| `recipes-bsp/trusted-firmware-a/trusted-firmware-a/0001-plat-add-Tiger-early-TF-A-boot-path.patch` | `2175cbecfaca3c54f6ab593854769347addee7c68c3bf846b5c888dd30d3d089` |

分支差异限于 `layer.conf` 和两次文件移动。QEMU 补丁、minboot、机型配置及 TF-A 参数按逐文件比对保持一致。这份工程候选为本地提交，公开 `chapter6` 标签与 GitHub 取件留待发行阶段验证。

## 缺层与正式配置

使用新目录 `tiger:/home/oops/workspace/build-t019-explicit`，保留第 5 章原构建和此前的工程实测目录。两次临时编辑本轮的 `bblayers.conf` 后均运行 `bitbake -p`，并恢复默认文件后按正式顺序登记层。

| 附加层配置 | 退出 | 原始诊断 |
| --- | ---: | --- |
| 只有 `meta-tiger` | 1 | `ERROR: Layer 'meta-tiger' depends on layer 'meta-arm', but this layer is not enabled in your configuration` |
| 有 `meta-arm`、`meta-tiger`，缺 `meta-arm-toolchain` | 1 | `ERROR: Layer 'meta-arm' depends on layer 'arm-toolchain', but this layer is not enabled in your configuration` |

```bash
source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build-t019-explicit
# 在新的 conf/local.conf 设定 MACHINE = "tiger-aarch64"
bitbake-layers add-layer \
  /home/oops/workspace/meta-arm/meta-arm-toolchain \
  /home/oops/workspace/meta-arm/meta-arm \
  /home/oops/workspace/meta-tiger
bitbake-layers show-layers
bitbake-layers show-appends
bitbake-getvar --value MACHINE
bitbake-getvar -r trusted-firmware-a SRC_URI
bitbake-getvar -r trusted-firmware-a SRCREV_tfa
bitbake-getvar -r trusted-firmware-a EXTRA_OEMAKE
bitbake-getvar -r trusted-firmware-a S
bitbake-getvar -r trusted-firmware-a --value --ignore-undefined EXTERNALSRC
```

实际层标识依次为 `core`、`yocto`、`yoctobsp`、`arm-toolchain`、`meta-arm`、`meta-tiger`，机型为 `tiger-aarch64`。`show-appends` 在 2.10.4 配方下显示本章的新追加路径。实际 `SRC_URI` 包含 `name=tfa;branch=lts-v2.10`、上游已有的 `0001-qemu_measured_boot.c-ignore-TPM-error-and-continue-w.patch` 和本章平台补丁。`SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813`。展开的 `EXTRA_OEMAKE` 使用 `PLAT=tiger DEBUG=1`，构建和安装目标均为 `bl1 bl2 bl31 fip`。`S` 指向本轮 `tmp/work/tiger_aarch64-poky-linux/trusted-firmware-a/2.10.4/git`，有效环境中无 workspace、`EXTERNALSRC` 或 `EXTERNALSRC_BUILD`。

冻结稿 §6.3.3 的原样 `bitbake-getvar -r trusted-firmware-a EXTERNALSRC` 返回 1，stderr 为 `The variable 'EXTERNALSRC' is not defined`。增加 `--value --ignore-undefined` 后返回 0，取值为空。

冻结稿 §6.4.1 的旧缓存查询有一处顺序问题。服务器原 `build/conf/bblayers.conf` 引用原地的 `meta-tiger`，没有登记 `meta-arm`。在相同依赖条件的隔离探针里，若先切到第 6 章候选，再执行 `bitbake-getvar --value DL_DIR` 与 `bitbake-getvar --value SSTATE_DIR`，两条均退出 1。保持相同探针、改用第 5 章 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` 的干净导出后，两条均成功。作者可把查询提前到 §6.1.1 切换标签前，或在仍登记第 5 章检出的目录查询。

## 上游取件与本轮缓存

保留冻结稿 §6.3.2 的公开 GitHub HTTPS 首选、Gerrit HTTPS 备用及 TF-A 专用 HTTP/1.1 设置。未改原配方 Git URI、命名或版本。按 A6-001 先从 `/home/oops/workspace/build/downloads/` 复制普通下载，排除 `*trusted-firmware-a*` 和 `*.lock`，确认目标中没有 TF-A。使用只对取件探针生效的 `BB_FETCH_PREMIRRORONLY = "1"`，运行 `bitbake -R conf/a6-fetch-proof.inc -c fetch trusted-firmware-a`。BitBake 开始从官方 GitHub 全量克隆，本轮超过 520 秒退出 124，第二次重试由本会话中止，退出 1。服务器上的独立精确 SHA 浅取件和公开 refs 查询也分别超时。官方镜像网页可查到同一固定提交，A6-001 保存了该公开 Git 路线此前的成功实测。 [官方镜像的锁定提交](https://github.com/TrustedFirmware-A/trusted-firmware-a/commit/569e16caad976a0684147da1ecc6333fd9b7f813) · [A6-001 公开取件实测](t019-chapter6-a6-001-reader-20261201.md)

本轮正式构建用普通 Git 下载缓存恢复。将 `build-t019-reader/downloads/git2/github.com.TrustedFirmware-A.trusted-firmware-a.git` 复制到新目录独立的 `downloads/git2/`，核对 `remote.origin.url`、`git fsck --connectivity-only`、无外部 alternates、固定提交属于 `lts-v2.10`，再执行相同的 BitBake fetch，退出 0。配置仍用公网地址，常规构建时移除探针限制。读者首次取件需要所列公网镜像可达，或已经有来自该地址且包含同提交的普通 BitBake Git 缓存。本轮只验证了暖缓存构建，空 TF-A 缓存的公网全量克隆未跑通。

## 正式构建与部署

本轮 `conf/a6-cache.inc` 按顺序使用 `build-t019-reader/sstate-cache`、`build/sstate-cache` 和 `build-t019-qemu/sstate-cache` 三个普通文件镜像。同一新目录有独立 `tmp` 和 helper recipe sysroot。

```bash
bitbake -R conf/a6-cache.inc -c patch trusted-firmware-a qemu-system-native
bitbake -R conf/a6-cache.inc -c compile -f trusted-firmware-a
bitbake -R conf/a6-cache.inc trusted-firmware-a qemu-helper-native
bitbake -R conf/a6-cache.inc fiptool-native
bitbake -c fetch trusted-firmware-a
bitbake trusted-firmware-a qemu-helper-native
```

以上均退出 0。正式补丁任务实际执行，TF-A 先应用上游已有补丁，再从新路径应用 Tiger 平台补丁。`plat/tiger` 实际源码和持久 TF-A 提交逐文件一致。QEMU 先应用最小 tiger 板型补丁，再应用只读 FIP 补丁，补丁后的 `hw/arm/tiger.c` blob 为 `a59abea28c65331972945958feb6868bd3538419`。TF-A `do_compile` 已强制运行取证，组合构建完成 1071 项任务，其中 1057 项无需重跑。QEMU 本体 `do_populate_sysroot_setscene` 命中 sstate，`qemu-helper-native:do_addto_recipe_sysroot` 在新目录实际执行。随后无 `-R` 的 fetch 和组合构建分别为 2/2 项和 1071/1071 项无需重跑。原始告警包含本地哈希等价服务、uninative 回落和强制编译标记。

```bash
QEMU="$(bitbake-getvar -r qemu-helper-native --value STAGING_BINDIR_NATIVE)/qemu-system-aarch64"
DEPLOY="$(bitbake-getvar -r trusted-firmware-a --value DEPLOY_DIR_IMAGE)"
"$QEMU" --version
```

QEMU 为 8.2.7，运行路径为 `/home/oops/workspace/build-t019-explicit/tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64`。固件部署目录为 `/home/oops/workspace/build-t019-explicit/tmp/deploy/images/tiger-aarch64`。产物摘要如下，三个 ELF、minboot、fiptool 的摘要和软链接清单详见归档。

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `qemu-system-aarch64` | 28545544 | `af65b478a3cf9872f45218ffa0387770642a56c63462cc643784e8323e4d6ee8` |
| `bl1-tiger.bin` | 24053 | `758e5562e6aeda525495d834286b339e1edfcc77507e578cb36e3ea1c529cf86` |
| `bl2-tiger.bin` | 20809 | `8691a3a1d44764acf403ab0812ad8d021bf2afaace373bb74fa18e4b61836842` |
| `bl31-tiger.bin` | 28689 | `9d421f6a5e5c40ce5ad84d2441e43db64ddc5029cac63ba4e8789ff9f86a574e` |
| `fip-tiger.bin` | 49634 | `430a87499dfc7cb5755ea623479c3969d4e16d6e5ad3a65d872fe534cd9d7d1c` |

同目录 `tmp/sysroots-components/x86_64/fiptool-native/usr/bin/fiptool info "$DEPLOY/fip-tiger.bin"` 退出 0，仅列 BL2 `--tb-fw`（偏移 `0x88`，长度 `0x5149`）和 BL31 `--soc-fw`（偏移 `0x51d1`，长度 `0x7011`）。

## BL31 启动及拒绝用例

```bash
"$QEMU" -machine "tiger,fip=$DEPLOY/fip-tiger.bin" \
  -accel tcg -cpu cortex-a53 -smp 1 -m 1024 \
  -bios "$DEPLOY/bl1-tiger.bin" -nic none -display none -serial mon:stdio
```

用上面的原样 argv 在真实终端启动，UART 记录了 `TIGER BL1: entered EL3`、`TIGER BL2: entered EL1`、`TIGER BL31: entered EL3`，最后为下列交接标记。发送 Ctrl+A，再按 x，宿主退出 0。

```text
NOTICE:  TIGER BL31: handoff 0x40106180, entry 0x40400000; stopping before runtime services
```

独立 GDB/QMP 复验捕获 `0x0/EL3h → 0x40100000/安全 EL1h → 0x40400000/EL3h`。ROM raw BL1、物理 FIP 数据与输入逐字节一致，DDR 中的 BL2、BL31 与 FIP 解包及部署二进制逐字节一致。带断点和无断点冷启动都停在 BL31 `tiger_park` 的 `0x40404420`。缺失 FIP、坏 magic、越界 ToC、截断 FIP 全部在 BL1 停驻，四例均无 BL2 执行。QMP 六个进程在记录终态后均经 `quit` 退出 0。实测边界止于 BL31 早期入口及停驻。

## minboot 回归

首次用后读配置 `-R conf/minboot.inc` 将 `MACHINE` 设为 `tiger`。构建虽返回 0，部署的 `.qemuboot.conf` 仍为 `qb_default_fstype = ext4`，实际 `runqemu` 在宿主查找根文件系统失败，退出 1。仅在启动前修改 `MACHINE` 也无法修复已经生成的错误配置。

随后在隔离构建的 `local.conf` 提前设定 `MACHINE = "tiger"`，保留全部层并确认 `QB_DEFAULT_FSTYPE=none`。用 `bitbake -R conf/a6-cache.inc minboot-image` 重新生成，退出 0，741 项任务全部通过，其中 726 项无需重跑。新 `minboot-image-tiger.qemuboot.conf` 同时给出 `qb_default_fstype = none`、`qb_rootfs = none` 和 `qb_default_bios = minboot-0.1-tiger.bin`。

```bash
runqemu /home/oops/workspace/build-t019-explicit/tmp/deploy/images/tiger/minboot-image-tiger.qemuboot.conf \
  nographic nonetwork
```

取证时在上述命令追加 `qemuparams=-S -qmp unix:<临时 socket>,server=on,wait=off`。实际 argv 使用本构建的 helper，含 `-machine tiger` 和 `-bios .../minboot-0.1-tiger.bin`，未传 `fip=`。QMP 核对复位 `PC=0`、EL3h 后继续，UART 输出 `TIGER: Hello from UART0!`，QMP `quit` 后宿主退出 0。隔离配置随后恢复为 `tiger-aarch64`。

两种机型的 helper 落在同一个 native sysroot 路径，实际二进制摘要不同。minboot 使用的版本为 `442f0dd44c5fac3005c2a9fdc4284e7cafb9e6440308333a044c9b96eda9a2b8`，raw minboot 为 `30fd31b9a3c2ff90dbaf922e83e8dcfaf5b785d4eaa8e80ed31bf00e1195379a`。恢复 `tiger-aarch64` 后以 BitBake 恢复 helper，SHA-256 重新匹配本报告 TF-A 启动所用的 `af65b478a3cf9872f45218ffa0387770642a56c63462cc643784e8323e4d6ee8`。

## 供后续成员使用

- §6.1.3～§6.3.1 的显式依赖、路径和注册顺序按新工程通过。§6.1.1 的公开 tag 流程留待发行后验证。§6.3.3 若直接查询 `EXTERNALSRC`，需解释退出 1 的预期，或改用本报告验证的无值查询。
- §6.4.1 的旧缓存路径查询应在切换配套树前完成，或使用仍指向旧章层的构建配置。当前候选上的 `MACHINE=tiger` 回归同样需要注册显式依赖层。此前发布的第 4、5 章工程取件保持原发布基线。
- §6.4 的首次构建、任务摘要和缓存说明应引用本轮条件。当前构建用暖 TF-A Git 下载及普通 sstate，QEMU sysroot 来自缓存，TF-A 编译及 helper sysroot 准备实际执行。A6-001 的公网成功及 QEMU 冷编译属于前一候选，应按版本引用。§6.4.2～§6.4.3 的终端退出、分阶段读回和四种失败诊断可引用本轮日志。
- QEMU 工程师可从 `tiger:/home/oops/workspace/build-t019-explicit` 复用本轮生成的 `tmp/work/.../qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64` 和 `tmp/deploy/images/tiger-aarch64`。该目录的 `explicit-evidence/10-inputs-and-deploy.txt` 给出完整路径，`11-tfa-debug/` 含可独立复核的 FIP、DDR 读回、GDB/QMP 及端点记录。minboot 的实际入参见 `11-minboot-qemu-actual.txt`。

## 归档与终态

- [原始证据归档](t019-chapter6-explicit-layer-raw-20261201.tar.gz) 含 294 项。服务器与 OPC 两端的 SHA-256 均为 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`。工程 Git 差异与文件摘要在 `01-*`，缺层及旧章查询在 `03-*`，有效层和变量在 `04-*`，网络与缓存记录在 `06-*`，构建在 `07-*` 至 `09-*`，产物及运行在 `10-*`、`11-*`。
- 隔离 BitBake 服务已执行停止，试验 QEMU 均已退出。复核共享 build 配置、旧隔离目录配置和持久源码工作树。工程 feature 干净，`main` 和既有标签保留原引用。书稿 HEAD、blob 和工作树 SHA-256 与冻结值一致。
