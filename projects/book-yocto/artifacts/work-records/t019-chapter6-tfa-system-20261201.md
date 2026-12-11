# T-019 第 6 章 TF-A 平台集成及启动实测

记录人 `book-yocto / yocto-engineer`，2026-12-01。依据 D-021、D-022、用户授权的串行协调，以及架构、Yocto 准备和 QEMU 交接。本阶段交付工程补丁、正式部署产物和实际启动回执，供架构复核及作者使用。第 6 章正文继续固定。

## 固定版本与构建环境

| 对象 | 实际检出或输入 |
| --- | --- |
| OPC 起点 | `D:/opc-book-yocto`，`feature/book-yocto/t-019-chapter6-tfa@1c02cd160096cb7b29732b32c305c659d86c3c15` |
| 固定书稿 | `D:/book-yocto`，`feature/t-019-chapter6-tfa@7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，第 6 章 blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`，工作树 SHA-256 `98d1b42056eaf2e142ebfb6f3c8faa5ca8eead23e6fba473c998f5c33cb062fe` |
| Poky / 工具 | `tiger:/home/oops/workspace/poky`，`scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`，BitBake 2.8.1，配方交叉 GCC 13.4.0 |
| meta-arm | `tiger:/home/oops/workspace/meta-arm`，`scarthgap@0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`；`meta-arm-toolchain` 的 collection 为 `arm-toolchain`，依赖 `core`；`meta-arm` 依赖 `core arm-toolchain` |
| TF-A 源码 | `tiger:/home/oops/workspace/sources/trusted-firmware-a`，上游 `lts-v2.10@569e16caad976a0684147da1ecc6333fd9b7f813`，应用原配方基线补丁后为 `847f6afbe6c993fe16d8f104ec612a73db10a025`，本轮 `devtool@d9bce9bf95d134bdc5c94cad93df5d6578254685` |
| meta-tiger | `tiger:/home/oops/workspace/meta-tiger`，`feature/t-019-chapter6-tfa` 从 QEMU 交付的 `ba75dba41567cfe25b5b44f51b56bd9bfcdadbfd` 前进到 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` |
| QEMU | 模型工作树 `tiger:/home/oops/workspace/build-t019-qemu/qemu-source`，`77e4e217d1e9444fdef89f16402486535104806d`；实际运行 QEMU 8.2.7，helper 二进制 SHA-256 `94e8390b0c8cabe03d5f4ffefbe5527bc8759bd8ed75e3be8d0ecd93225b3760` |

## 从开发检出到正式配方

在 `tiger:/home/oops/workspace/build-t019-tfa` 用 `bitbake -c prepare_recipe_sysroot trusted-firmware-a` 准备交叉环境。在持久源码中增加 `plat/tiger`，以标准 BL1、BL2、BL31 入口和上游内存映射/FIP I/O 实现本章路径。初期构建依次发现 I/O 头文件顺序、平台汇编宏、崩溃控制台和 BL31 的链接钩子缺项。首轮原型上，缺失及截断 FIP 会落到通用异常终点。根据该轮证据，对 BL1 的 FIP 窗口同步外部读异常补充带 FAR/ESR 的诊断，并检查 ToC 声明的末字节可读性。开发态最终构建退出 0，采用该轮部署产物的五个启动和拒绝用例均通过。开发配方写入源码工作树两份宿主工具 Makefile 的编译参数已按原基线复原，仅提交平台目录。

```bash
cd /home/oops/workspace/poky
source oe-init-build-env /home/oops/workspace/build-t019-tfa
devtool finish trusted-firmware-a /home/oops/workspace/meta-tiger --mode patch --no-overrides --no-clean
```

`devtool finish` 退出 0。`--no-overrides` 保留独立的 `qemuarm64-secureboot` 开发分支，`--no-clean` 保留已取证的开发构建产物，TF-A 的工作区 append 已移除。导出 patch 与源码提交的稳定 patch-id 均为 `9e89c35aba806805e18ddee1a41838413e430808`。提交文件位于 `/home/oops/workspace/meta-tiger/dynamic-layers/meta-arm/recipes-bsp/trusted-firmware-a/`。

| 文件 | SHA-256 |
| --- | --- |
| `trusted-firmware-a_2.10.4.bbappend` | `72207d5212b0ca47033c9ea36ae4226b0f1fd32a60feac4b94cf930dd8e266e9` |
| `trusted-firmware-a/0001-plat-add-Tiger-early-TF-A-boot-path.patch` | `2175cbecfaca3c54f6ab593854769347addee7c68c3bf846b5c888dd30d3d089` |

正式 append 锁定配方版本，仅给 `tiger-aarch64` 应用补丁，设定 `PLAT=tiger`、`DEBUG=1` 和构建、安装目标 `bl1 bl2 bl31 fip`。平台设定 `NEED_BL33=no`，BL2 的镜像描述只有 BL31。层的 `BBFILES_DYNAMIC` 以 `meta-arm` collection 为加载条件，旧有 minboot 工程无需为本章引入该层。

在 `tiger:/home/oops/workspace/build-t019-tfa-formal` 从独立配置运行以下命令。该目录注册 Poky 三层、`meta-tiger`、`meta-arm-toolchain` 和 `meta-arm`。保留准备阶段为上游连接超时配置的同提交本地 Git premirror，使用已有下载缓存和 sstate 镜像，构建目录与共享工程隔离。

```bash
cd /home/oops/workspace/poky
source oe-init-build-env /home/oops/workspace/build-t019-tfa-formal
bitbake-layers show-layers
bitbake-layers show-appends
bitbake -e trusted-firmware-a
bitbake trusted-firmware-a
```

正式解析的 `S` 在 `build-t019-tfa-formal/tmp/work/tiger_aarch64-poky-linux/trusted-firmware-a/2.10.4/git`，无 workspace 层和 `EXTERNALSRC`。实际 `SRC_URI` 先应用 meta-arm 原有 `0001-qemu_measured_boot.c-ignore-TPM-error-and-continue-w.patch`，再应用 Tiger 平台补丁。补丁后的 `plat/tiger` 与持久源码提交逐文件对账一致。正式构建退出 0，934 项任务完成，其中 878 项无需重跑。`do_install`、`do_deploy`、包 QA 均完成。构建有 3 条缓存/宿主环境警告，包括本地哈希等价服务与 sstate 镜像并用，以及本机未启用 uninative。UART 另记录 Cortex-A53 4 条 erratum workaround 提示，作为该 QEMU 教学配置的实际输出保留。

## 产物、链接区间和交接

正式部署目录 `tiger:/home/oops/workspace/build-t019-tfa-formal/tmp/deploy/images/tiger-aarch64`。meta-arm 配方部署带机型后缀的产物及短名软链接 `bl1.bin`、`bl2.bin`、`bl31.bin`、`fip.bin` 和三个阶段的 `.elf` 软链接。完整 ELF 和二进制摘要见归档 `18-formal-boot/inputs.sha256`，实际软链接见 `17-deploy-files.stdout`。

| 正式产物 | 字节 | SHA-256 |
| --- | ---: | --- |
| `bl1-tiger.bin` | 24053 | `e5f5c41378ce4c293d9fd823e68381d08e783079b89011b439b027443076520a` |
| `bl2-tiger.bin` | 20809 | `84ffbe5fa7cc3dc8221fc29478553567734abc3662db7b047cb3099c350c3363` |
| `bl31-tiger.bin` | 28689 | `df75b79b3b18b0799f4182c5ba51f2c9e5cd656f838140819cc427f5dc1e8b70` |
| `fip-tiger.bin` | 49634 | `91d7186d0fd59b7da43a8805380673a1c9d8f8efd099e0b9ddfa7adef776dc99` |

`fiptool info` 和解包退出 0。FIP 仅含 `tb-fw`（BL2，偏移 `0x88`，长度 `0x5149`）和 `soc-fw`（BL31，偏移 `0x51d1`，长度 `0x7011`）。末偏移 `0xc1e2`，本轮物理有效映射为 `[0x0a000000, 0x0a00c1e2)`，模型容量窗口为 `[0x0a000000, 0x0b000000)`。在复位暂停状态，QMP 物理读回的实长 FIP 和 ROM raw BL1 分别与输入逐字节相同。GDB 在 BL2、BL31 的入口处读回 DDR，均与其 FIP 解包和正式 `.bin` 逐字节相同。

| 阶段 | 区间及交接实证 |
| --- | --- |
| BL1 | ELF 入口 `0x0` 与复位 PC 一致，`PSTATE=0x400003cd`，安全 EL3h。ROM 实际文件区间 `[0x0, 0x5df5)`，ELF RAM 实占 `[0x40000000, 0x4000a000)`，平台为 BL1 RAM 预留至 `0x40100000`。传给 BL2 的 `x1=0x400000f0`，等于 BL1 的 `bl2_layout` 地址。 |
| BL2 | `[0x40100000, 0x40400000)` 内运行，ELF 尾 `0x4010f000`，FIP 字节实际写入 `[0x40100000, 0x40105149)`。入口 `PC=0x40100000`、`CPSR=0x3c5`、`SCR_EL3=0x630`（NS=0），即安全 EL1h。通过上游 SMC 路径返回 BL1 交接，BL1 实际输出 `Booting BL31`、`SPSR = 0x3cd`。 |
| BL31 | `[0x40400000, 0x40800000)` 内链接，ELF 尾 `0x40408480`，FIP 字节实际写入 `[0x40400000, 0x40407011)`。入口 `PC=0x40400000`、`CPSR=0x3cd`，安全 EL3h。入口 `x0=0x40106180`，等于 BL2 的 `next_bl_params`。标准入口切换到 EL3t 后，平台 early setup 验证 BL31 入口描述，输出受控停止标记；实测终态 `PC=0x40404420`，位于该 ELF 的 `tiger_park`，`PSTATE=0x200002cc`。 |

固定模型在 CPU 复位前提供 RAM，章节中的可写段、栈、页表和交接参数使用该 RAM。BL1 与 BL2 都使用只读 FIP 地址窗口，PL011 为 `0x09000000`、输入时钟 24 MHz。两次 handoff 的参数地址分别在前一阶段实际占用区。BL31 停在平台早期入口，范围止于运行时初始化前。GIC、PSCI 服务、SPI NAND、DDR 训练、BL33、认证和安全启动链功能均留在本章实测范围之外。

## 正式启动和缺失、坏件诊断

```bash
QEMU=/home/oops/workspace/build-t019-qemu/tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64
DEPLOY=/home/oops/workspace/build-t019-tfa-formal/tmp/deploy/images/tiger-aarch64
BL1="$DEPLOY/bl1-tiger.bin"
FIP="$DEPLOY/fip-tiger.bin"
"$QEMU" -machine "tiger,fip=$FIP" -accel tcg -cpu cortex-a53 -smp 1 -m 1024 \
  -bios "$BL1" -nic none -display none -serial stdio -monitor none
```

启动取证另加本地 QMP socket，断点用例再加 `-S -gdb`。实际完整 argv 在每个用例的 `.argv` 文件。QMP 用 `stop` 固定终态并读寄存器，再以 `quit` 结束 QEMU。下表的退出码为宿主 QEMU 退出状态，固件结果由 UART 和终态 PC 判定。

| 用例 | UART 与终态 | 宿主退出 |
| --- | --- | ---: |
| 正式 BL1 + 正式 FIP，带 GDB 断点 | BL1 EL3 → BL2 EL1 → BL31 EL3，`handoff 0x40106180, entry 0x40400000; stopping before runtime services`，停在 BL31 `0x40404420` | 0 |
| 相同输入，无 GDB 的冷启动 | 同一三级顺序和 UART 终点，停在 BL31 `0x40404420` | 0 |
| `-machine tiger`（窗口未映射） | `FIP read aborted at 0xa000000 (ESR_EL3=0x96000010)`，停在 BL1 `0x2a5c` | 0 |
| 尺寸不变，FIP magic 首字节改为零 | `invalid FIP at 0xa000000`，停在 BL1 `0x2a5c` | 0 |
| magic 完整，第一条目偏移改为 `0x01000001` | 同一 `invalid FIP`，停在 BL1 `0x2a5c` | 0 |
| FIP 截断到 256 字节 | `FIP read aborted at 0xa00c1e1 (ESR_EL3=0x96000010)`，停在 BL1 `0x2a5c` | 0 |

四个拒绝用例均未执行到 BL2。FIP 声明长度由 ToC 定界，固件验证条目、上限和末字节可读；真实映射长度由 QEMU 文件承载。本章的损坏检查覆盖表头、条目越界及截断，载荷内容完整性和身份认证另属后续验证。

## 证据及交接

- 服务器证据目录 `tiger:/home/oops/workspace/build-t019-tfa/t019-system-evidence`。正式构建命令、输出和退出码在 `15-*`、`16-*`；补丁、编译、安装、部署及三张链接 map 在 `17-*`；正式六个启动用例的 UART、GDB、QMP、读回、摘要、退出与复验脚本在 `18-formal-boot/` 和 `verify-tiger-formal.py`。原始失败构建及启动迭代在较早编号中。
- 旧配置回归在 `tiger:/home/oops/workspace/build-t019-qemu` 使用 `MACHINE=tiger` 和原有无 meta-arm 层配置。`bitbake-layers show-appends` 确认 TF-A 动态 append 未生效，`bitbake -n minboot-image` 退出 0。通过已部署的 `minboot-image-tiger.qemuboot.conf` 执行 `runqemu`，实际 argv 使用同一 helper、`-machine tiger` 和 `minboot-0.1-tiger.bin`。核对复位 PC=0/EL3h，收到 `TIGER: Hello from UART0!`，QMP 退出 0。argv 和启动日志在 `19-*`。
- OPC [原始证据归档](t019-chapter6-tfa-system-raw-20261201.tar.gz) 与 tiger 上的归档 SHA-256 一致，为 `9e05c15a327177b71e1a9e80bd99c1121c345e05463b4c591f74abdbdb31591f`，存档目录共 337 项。三个隔离构建的 BitBake 服务均已执行停止，试验 QEMU 均已退出。共享构建配置、原 QEMU 源码和工作区、两个既有隔离构建的配置及固定书稿已核对。TF-A 源码与 meta-tiger feature 工作树均干净。配置和 Git 终态见 `20-*`。
- 架构复核可直接从正式配套工程 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`、上述 QEMU 和正式部署文件复验。作者应以三阶段实际入口、只读 FIP、正式配方增量与 BL31 早期终点修订第 6 章。工程交付后的架构复核、正文修订及独立审校继续由项目经理衔接。
