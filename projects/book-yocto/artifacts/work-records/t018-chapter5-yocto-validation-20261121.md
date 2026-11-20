# T-018 第 5 章 Yocto 实测与复核

**结论 `revise`。** VY5-01～08 已取到当前配置、计划、代表签名或发布版运行证据。第 5 章应回填机型特性、provider 两态和复跑结果，并补明确的续做与恢复条件。VY5-09 待平台输入具备。

- 执行者 `book-yocto / yocto-engineer`，2026-11-21。依据 [T-018](../../TASKS.md)、[D-010、D-013、D-015、D-017](../../DECISIONS.md) 和[第 4 章人工校审参考](t016-chapter4-manual-review-style.md)。
- 固定稿 `D:/book-yocto`，`feature/t-018-chapter5-revision@96d127f0bc51478c9e2c3067a36afd3c4a749b5e`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，blob `0180983dd2fd062e1b12b36e2488d24288d19757`，工作区文件 SHA-256 `27b9d7661b6568682ce872b86c6411cfc3a1b7d1b10563927aaec187cd9130ba`。OPC 起点 `d8708b8871389ca1085f2f94322fa949f46f0e6b`。
- `tiger` 上 `meta-tiger` 为干净的 `main@79d9696c1d37fcbf65724eb05a253b3168d2eab7`，与 `chapter4` 解引用一致。Poky 为干净的 `scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`，BitBake 2.8.1，实测配方配置记录 `poky` 5.0.20、`ubuntu-24.04`。共享 `local.conf` 起点为 `MACHINE = "tiger"`，`/dev/net/tun` 可写。
- 共享构建的 `BBLAYERS` 登记了 `build/workspace`，其中 `qemu-system-native_8.2.7.bbappend` 继承 `externalsrc` 并指向用户的持久 QEMU 源码。首次隔离准备保留了该层，随后 `devtool status` 自行登记第二个 workspace 层，解析因重复 `workspacelayer` 失败。有效实验使用独立目录和按 `chapter4` 导出的 `meta-tiger`，仅在实验副本排除该层，保留原 `local.conf` 的其余设置。配置、干跑和签名在临时构建树内执行，minboot 在另一套发布态临时树中构建。

## 实测和对应的 Y5 意见

### VY5-01 / Y5-001 · 起点、对照和恢复

依次观察 `tiger`、`qemuarm64`、`tiger-aarch64`。三个状态的 `bitbake-getvar --value MACHINE`、全局 `bitbake -e` 和 `bitbake -e core-image-minimal` 均退出 0。对照机型中实测 `DISTRO="poky"`、`MACHINE_FEATURES="alsa bluetooth usbgadget screen vfat rtc qemu-usermode"`、`IMAGE_INSTALL="packagegroup-core-boot "`（保留引号内尾随空格）。三类变量的实际展开、赋值历史及各机型的部署路径见 `01-*-global/image`。恢复实验副本的原配置字节后，`01-recovered-machine` 打印 `tiger` 并退出 0。发布态 minboot 复跑见 VY5-08。

正文仍需说明续做时如何核对备份的来源。应以本次实验开始时的 `tiger` 配置为恢复点。共享构建若仍启用 QEMU 源码覆盖，发布版复跑需使用隔离的发布态构建配置。

### VY5-02 / Y5-002 · 配置查找与缺失

无匹配文件时，`bitbake -n core-image-minimal` 退出 1，stderr 原文包含 `MACHINE=tiger-aarch64 is invalid. Please set a valid MACHINE in your local.conf, environment or other configuration file.`。有两个同名文件时，`BBPATH` 中临时构建目录排在 `meta-tiger` 前面，`T018_LOOKUP` 从仅有 layer 文件时的 `layer-machine-file` 变为 `build-machine-file`，两次查询均退出 0。证据为 `02-missing`、`02-layer-only`、`02-shadow` 和 `00-layers`。

正文的缺失实验只适用于所有有效搜索根均无匹配项的情况。续做时应先核对首命中来源，存在所需文件时直接进入下一段。

### VY5-03 / Y5-003 · 包含、赋值和调优

缺失的 `include` 退出 0，后续标记成功展开。缺失的 `require` 退出 1。找到的文件含无效语法时，两种包含均退出 1。同变量两个 `?=` 保留 `first`，两个 `??=` 得到 `last`，夹有普通赋值则得到 `ordinary`。机型 override 生效，值为 `active-machine-override`。`03-*` 保留诊断及变量历史。

只包含 Cortex-A53 定义时，读取到 `DEFAULTTUNE="cortexa53"`、`TUNE_FEATURES="aarch64 crc cortexa53"`、`TUNE_CCARGS=" -mcpu=cortex-a53+crc -mbranch-protection=standard"`、`TUNE_ARCH="aarch64"`、`PACKAGE_ARCH="cortexa53"`。在同一文件前预设 `DEFAULTTUNE="cortexa57"` 则保留该赋值，但仅包含 A53 定义时，A57 对应的特性未展开。正文宜把“已赋值就保留”与“有匹配定义才形成有效调优”连在一起。

### VY5-04 / Y5-004 · 特性、产物格式与串口

追加前 `IMAGE_FSTYPES="tar.gz"`，变量无普通取值时 `+=` 得到 `IMAGE_FSTYPES=" tar.bz2 ext4"`（有前导空格）。预设 `IMAGE_FSTYPES = "cpio"` 时得到 `IMAGE_FSTYPES="cpio tar.bz2 ext4"`。`KERNEL_IMAGETYPE="Image"`、`SERIAL_CONSOLES="115200;ttyAMA0"` 均实际展开。`04-*` 保存各阶段输入及变量历史。

固定稿直接写 `MACHINE_FEATURES = "serial"`，当前 OE-Core 的 `MACHINE_FEATURES_BACKFILL="rtc qemu-usermode"` 仍把最终值展开为 `MACHINE_FEATURES="serial rtc qemu-usermode"`。在机型文件副本追加 `MACHINE_FEATURES_BACKFILL_CONSIDERED += "rtc"` 后，实测最终值为 `MACHINE_FEATURES="serial qemu-usermode"`，查询退出 0。正文可以说明默认回填，或采用这行配置并回填新的展开值。`SERIAL_CONSOLES` 的消费依据见 `04-consumers`，实际 Linux 控制台、RTC 和文件系统运行留待具备对应接口时验证。
### VY5-05 / Y5-006、Y5-007 · 两态内核提供者

四条命令各自保存 stdout、stderr 和退出码，随后对查询输出运行独立的 `grep`。未追加首选项时，`MACHINEOVERRIDES="aarch64:tiger-aarch64"`，全局未打印设置 `PREFERRED_PROVIDER_virtual/kernel` 或 `BBMASK`。全局、镜像、`virtual/kernel` 查询均退出 0，内核目标实际选中 `PN="linux-dummy"`、`PV="1.0"`。首个 dry-run 尝试获取 uninative 时超时，执行器记录 124。使用既有下载目录并禁网后，短时限尝试运行至任务 2877，执行器记录 124。延长等待时间后，`05-offline-before-complete` 完整退出 0，原文为 `NOTE: Tasks Summary: Attempted 3415 tasks of which 0 didn't need to be rerun and all succeeded.`。这是 dry-run 的计划摘要。

临时加入两行后，全局查询仍退出 0，读到 `PREFERRED_PROVIDER_virtual/kernel="linux-tiger"` 和 `PREFERRED_VERSION_linux-tiger="6.6%"`。`-e virtual/kernel`、`-e core-image-minimal` 和 `-n core-image-minimal` 均退出 1，两个目标查询的 stdout 均无 `PN`/`PV`。`-e virtual/kernel` 的 stderr 为 `ERROR: Nothing PROVIDES 'virtual/kernel'`，六条候选中五条因机型不兼容跳过，`linux-dummy` 因首选被设为 `linux-tiger` 跳过。`-e core-image-minimal` 的 stderr 还包含 `ERROR: Nothing RPROVIDES 'kernel-module-loop'`，末级链路为 `core-image-minimal` → `packagegroup-core-boot` → `udev` → `util-linux` → `kernel-module-loop`。`-n` 当前失败链为 `core-image-minimal` → `virtual/kernel`。因此本章应回填两条目标查询均失败的观测值，并保留两条失败链各自的原因。撤回首选项后重新查全局状态，证据见 `05-withdraw`。

### VY5-06 / Y5-005 · 首选版本和源码选择

`bitbake-layers show-recipes 'linux-*'` 退出 0。用 `qemuarm64` 上真实可用的 `linux-yocto` 配方做对照。原值和显式 `PREFERRED_VERSION_linux-yocto = "6.6%"` 均选中 `linux-yocto_6.6.bb`，查询打印 `PN="linux-yocto"`、`PV="6.6.151+git"`。改为 `999.0%` 后查询仍退出 0，回退到 `6.6.151+git`，stdout 保留 `WARNING: preferred version 999.0% of linux-yocto not available (for item virtual/kernel)` 和可用版本告警。对照配方的机器源码提交为 `SRCREV_machine="b96d2d770cab02b84c46606fa538ce027bee6b08"`，匹配输入来自 `SRC_URI` 的命名 Git 源。日志见 `06-list`、`06-qemu-baseline`、`06-match` 和 `06-miss`。暂定 `linux-tiger` 的真实 PN/PV、上游和正式补丁留待 VY5-09。

### VY5-07 / Y5-009 · 代表任务的签名

对 `tiger-aarch64` 的 `zlib 1.3.1:do_compile` 执行 `bitbake -S none -c compile zlib`。A53、A57 签名生成均退出 0。A57 使用实际的 `tune-cortexa57.inc`。该状态的独立 `-e zlib` 查询在解析阶段超时，执行器记录 124。A57 的编译参数来自已生成签名的 `bitbake-dumpsig` 实测结果。

| 调优 | 实测 `TUNE_CCARGS` | `do_compile` 任务签名 |
|---|---|---|
| A53 | ` -mcpu=cortex-a53+crc -mbranch-protection=standard` | `511f04b13a0732bdfce07e6e7ad63b401a09349cac0e0403bf13d44a072027a9` |
| A57 | ` -mcpu=cortex-a57+crc -mbranch-protection=standard` | `31616821625fc95f0e9440749971649492b04a5f440f203d5767b1261e5e618d` |
| 恢复 A53 | ` -mcpu=cortex-a53+crc -mbranch-protection=standard` | `511f04b13a0732bdfce07e6e7ad63b401a09349cac0e0403bf13d44a072027a9` |

恢复 A53 后查询和签名生成均退出 0，`bitbake-diffsigs` 对比初始、恢复签名时退出 0，未报告签名变化。这组证据仅支持所选任务的签名与调优关系。实际编译、全量任务变化、sstate 命中和重编时间仍无本组对照证据。原始 sigdata、dump 与差异输出见 `07-*`。

### VY5-08 / Y5-008 · QB 变量、配置生成与发布版运行

`tiger-aarch64` 的全局查询实际读到 `QB_SYSTEM_NAME="qemu-system-aarch64"`、`QB_MACHINE="-machine tiger -accel tcg"`、`QB_CPU="-cpu cortex-a53"`、`QB_SMP="-smp 1"` 和 `QB_MEM="-m 1024"`。新机型的 `core-image-minimal` 环境中为 `IMAGE_CLASSES=" license_image"`，`bitbake -c listtasks core-image-minimal` 退出 0，任务表中无 `do_write_qemuboot_conf`。当前覆盖范围为新机型的配置与任务解析，可启动镜像需随实际 BSP 补齐。

发布态恢复复跑使用 `MACHINE=tiger` 和隔离构建树。`bitbake minboot-image` 退出 0，构建回执原文为 `NOTE: Tasks Summary: Attempted 741 tasks of which 721 didn't need to be rerun and all succeeded.`。实际部署 `minboot-image-tiger.qemuboot.conf`、`minboot-0.1-tiger.bin`、ELF 和 map。配置与共享原部署文件 SHA-256 一致，分别为 `48f43417ee3168dbbbfaabb8192cc42b4573f20e85c9f46dd7557529796dd4ab`（启动配置）和 `6ea7d5bbe1f3113e51d5993441991533d61b69f31c147ce03fec49676a62efee`（裸固件）。

实际 `runqemu <临时部署目录>/minboot-image-tiger.qemuboot.conf nographic nonetwork` 由 `qemu-helper-native` 的 `recipe-sysroot-native/usr/bin/qemu-system-aarch64` 启动（SHA-256 `cea3657dbfc47f426663b699efaa4a63febcaf645d52853b0c0ecb048ad0ed50`）。真实 argv 含 `-nic none -machine tiger -accel tcg -cpu cortex-a53 -smp 1 -m 1024 -serial mon:stdio -serial null -nographic -bios .../minboot-0.1-tiger.bin`。stdout 观察到以下两行。通过伪终端发送 `Ctrl+a`、`x` 后，`runqemu` 退出 0。

```text
TIGER-CH4: Hello from UART0!
QEMU: Terminated
```

stderr 保留 `runqemu` 初次对 `None` 查环境时的 `Nothing PROVIDES 'None'` 和回退提示。它随后查询 `virtual/kernel` 并使用配置所指的 helper 完成启动。实验的精简终端环境另有 `tput` 缺少 `TERM` 的提示。构建中的镜像依赖、缓存及告警以原始日志为准。实际配置、四份产物摘要、实际 helper/argv 与返回码见 `08-assets.json`、`01-release-build` 和 `08-release-runqemu`。本轮运行覆盖冷启动和退出。

### VY5-09 / Y5-005、Y5-008 · 后续平台接口

未执行。当前没有 T-018 的真实 tiger 内核提供者、上游与 patch 基线、Image/DTB 装载契约、Linux 串口驱动或 SPI NAND 首次读取所需模型与 TF-A IO。现稿已区分裸固件与未来运行，保留后续首次使用门槛即可。

## 原始证据与终态

- 配置包包括 `t018-yocto-9dkigv1u/evidence`（首次 workspace 层冲突）、`t018-yocto-po2mczy8/evidence`（主实测）、`t018-yocto-u7c6x775/evidence`（禁网短时限与 RTC 补测）、`t018-yocto-2syawj9m/evidence`（禁网完整 dry-run）。各目录的 `commands.jsonl` 记录命令、工作目录、预期、耗时、独立退出码及原始输出文件名，`input-states.jsonl` 记录实验配置和输入摘要。 [配置、诊断和签名归档](t018-chapter5-config-raw-20261121.tar.gz)
- minboot 包目录为 `t018-minboot-2pi8qc_l/evidence`。包含发布树输入、构建与启动的原始 stdout/stderr/退出码、实际启动配置、产物和 helper 摘要，以及共享环境前后回执。 [minboot 构建与复跑归档](t018-chapter5-minboot-raw-20261121.tar.gz)

| 归档 | 本地与服务器一致的 SHA-256 |
|---|---|
| 配置、诊断和签名 | `23e6ce5929651b8bad78a640a89e61ca350cda7760231d83b174423b8b64ddde` |
| minboot 构建与复跑 | `f4984548fbe605ccb647688f19dcbbd5c22247e9b2f359d7855a4ebc2b2d460f` |

各实验副本的原始 `local.conf` 字节已恢复，试验机型文件已撤回，隔离 BitBake 服务均已停止。确认两份本地归档完整且没有进程占用后，已清理本轮五个临时目录。共享 `local.conf`、`bblayers.conf`、既有 `externalsrc`、原 minboot 启动配置和裸固件摘要一致。Poky、`meta-tiger` 和持久 QEMU 源码的分支、HEAD 和工作树均与起点一致。D-015 的持久源码仍是干净的 `devtool@56cca1395ef631f2b8300f708e9aaa56555429ef`。
