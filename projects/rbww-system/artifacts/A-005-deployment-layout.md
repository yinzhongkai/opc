# 报价系统成果物部署与目录设计

项目 `rbww-system` · A-005 · 0.3 · approved · 2026-12-26 · 负责人 `architect` · [T-031](../TASKS.md#t-031设计报价系统成果物部署与目录结构)

批准依据为 [D-019](../DECISIONS.md#d-019批准-a-005-03-并安排-deb-打包验证)，获批内容提交为 `a4d4045cd039cb440a512333a7c27e0cd8ad35dd`。打包与实测安排见 [H-010](../HANDOFFS.md#h-010安排构建工程师实现-deb-打包并验证安装与升级)。

**Ubuntu 24.04 上安装一个 `rbww-system` 软件包。** 按 [D-018](../DECISIONS.md#d-018服务端-deb-文件名和包内版本统一使用数字版本)，产品标签 `v1.0.1` 对应 `rbww-system-1.0.1.deb`。服务程序、网页、SQLite WASM 和数据库迁移随包一起更新。由 APT 和 dpkg 管理已安装版本，保留上一版安装包和升级前备份用于恢复。

## 1. 运行方式

首轮假设为一台 Ubuntu 24.04 LTS 主机、一个受控试用站点，可接受升级时短暂停服。由 systemd 托管一个 Drogon 进程，PostgreSQL 独立运行。主机故障会同时影响服务与数据库，备份要另存到独立位置。

```text
浏览器（固定的 HTTPS 站点）
  └─ Nginx :443                  TLS、访问范围、登录限速、请求大小
      └─ 127.0.0.1:8081         Drogon，页面鉴权、资源白名单和 API
          ├─ web/               对应版本的 HTML、脚本、样式、Worker、WASM
          ├─ PostgreSQL         本机 Unix 套接字，账号、权限、操作事件、行情
          └─ 上期所 HTTPS       可选的服务端定时采集，默认关闭
```

- `8081` 沿用历史试用端口作为示例。安装前核对占用，隔离验收另用独立端口和库。仅本机试用时可直连环回地址。远程试用通过受限的 HTTPS 入口，应用端口与数据库均限本机。
- Nginx 把页面、静态文件和 API 一并转交 Drogon。直接公开整个 `web/` 会绕过受保护页面的路由检查。保留外部 Host、浏览器 Origin、签名响应头、内容类型和现有同源隔离策略。代理覆盖客户端传入的转发标头，应用仅信任本机代理。验证 HTTPS 下的来源检查、登录与安全 Cookie，禁止用本地 HTTP 开关解决代理兼容问题。
- 网页用于账号管理与合成试算。正式报价客户端按 D-005、D-008 单独交付签名 Windows 安装包。当前后端已有 PDF 分析组件，独立分析进程待任务队列及端到端链路验证后再配置。浏览器中的 SQLite Worker 随网页交付。
- 受 D-012 的首次激活方式限制，试用入口限定在授权范围内。对外开放前要解决可预测初始密码的抢先激活风险。上期所信息对外使用须另行确认授权，参考价仅供展示。

## 2. 标签、文件名和包内版本

| 字段 | 示例 | 生成规则 |
|---|---|---|
| 产品 Git 标签 | `v1.0.1` | 取产品仓库本次发布的完整标签，格式为 `v主版本.次版本.修订号` |
| 交付文件 | `rbww-system-1.0.1.deb` | `rbww-system-<版本号>.deb`，版本号与包内 `Version` 一致 |
| Package | `rbww-system` | 后续版本使用同一包名，便于原地升级 |
| Version | `1.0.1` | 校验标签后去掉开头的 `v`，得到数字版本 |
| Architecture | `amd64` | x86-64 构建示例，写入与目标二进制一致的架构 |
| 构建清单 | `manifest.json` | 记录标签、完整提交、Ubuntu 版本、架构、依赖、迁移目标和草稿格式兼容范围 |

`v1.0.1` 是命名示例。产品标签与 OPC 框架标签分别维护。发布构建从干净的产品检出开始，确认指定标签解析到本次构建提交。缺少标签、标签格式不符、标签指向其他提交或工作树有改动时停止发布。每个标签、平台和架构只发布一份确定的内容。已发布内容需要修订时递增版本并创建新标签，例如 `v1.0.2`。保留原标签与原包。

首批按单一架构分发。若将来同时交付多种架构，分别放入 `ubuntu-24.04/amd64/`、`ubuntu-24.04/arm64/` 等发布目录，文件名保持一致。原生 C++ 服务的目标架构须写入控制字段。见 [Ubuntu 24.04 版本规则](https://manpages.ubuntu.com/manpages/noble/man7/deb-version.7.html) 和 [二进制包字段](https://manpages.ubuntu.com/manpages/noble/man5/deb-control.5.html)。

### 建议的打包流程

沿用产品的 CMake 构建。由 `install()` 定义文件清单和安装权限，CPack DEB 生成单个安装包。以下是产品仓库后续实现时的参数约定。

| CPack 参数 | 取值或来源 |
|---|---|
| `CPACK_GENERATOR` | `DEB`，按单包构建 |
| `CPACK_DEBIAN_PACKAGE_NAME` | `rbww-system` |
| `CPACK_DEBIAN_PACKAGE_VERSION` | 从校验通过的标签提取数字版本，例如 `1.0.1` |
| `CPACK_DEBIAN_FILE_NAME` | `rbww-system-${CPACK_DEBIAN_PACKAGE_VERSION}.deb` |
| `CPACK_DEBIAN_PACKAGE_ARCHITECTURE` | 原生构建取 `dpkg --print-architecture`，并核对 ELF 目标架构 |
| `CPACK_PACKAGING_INSTALL_PREFIX` | `/usr`，安装清单按下节相对该前缀组织 |
| `CPACK_DEBIAN_PACKAGE_SHLIBDEPS` | `ON`，分析可执行文件的动态库依赖 |
| `CPACK_DEBIAN_PACKAGE_DEPENDS` | 补充脚本所需的 PostgreSQL 客户端工具、证书等实际运行依赖 |
| `CPACK_DEBIAN_PACKAGE_CONTROL_EXTRA` | 随包管理服务账号、配置目录与服务生命周期的维护脚本 |

在干净的 Ubuntu 24.04 环境编译 Release，核对 Drogon、数据库客户端、PDF 组件及其链接依赖。通过目标系统的软件包解析运行库，私有库仅按实际需要及许可随包分发。核对维护人、包说明、许可证和脚本执行权限。对最终文件生成独立 SHA-256 校验值，随可信发布记录保存。详见 [CPack DEB 生成器](https://cmake.org/cmake/help/v3.28/cpack_gen/deb.html) 和 [Ubuntu 的动态库依赖分析](https://manpages.ubuntu.com/manpages/noble/man1/dpkg-shlibdeps.1.html)。

## 3. 安装后的目录

### 由 deb 包维护的文件

```text
/usr/lib/rbww-system/
├── rbww-server                      Drogon 服务的建议安装名
├── lib/                             可选私有动态库
└── db/
    ├── bootstrap/                   含 init_database.sh
    ├── migrations/                  保留完整迁移链和原始文件名
    ├── migrate.sh
    └── backup/                      含 backup.sh、restore.sh 及配套文件

/usr/share/rbww-system/
├── manifest.json                    版本与构建清单
└── web/
    ├── login.html                   登录
    ├── profile.html                 个人中心
    ├── accounts.html                账号管理
    ├── quotation.html               报价试算
    └── assets/                      原有相对路径、样式、脚本、Worker 和 WASM
        └── vendor/sqlite/           SQLite 浏览器组件

/usr/lib/systemd/system/
├── rbww-system.service
├── rbww-backup.service
└── rbww-backup.timer

/usr/share/doc/rbww-system/
├── copyright                        随包组件许可说明
├── README.md                        首装、升级、恢复说明
└── examples/                        主机配置、备份和 Nginx 站点示例
```

### 由主机维护的配置和数据

```text
/etc/rbww-system/
├── app.env                          服务运行配置
└── backup.env                       备份目标与独立数据库身份
/etc/nginx/conf.d/rbww-system.conf   站点配置
/etc/systemd/system/rbww-system.service.d/   可选的本机覆盖配置
/var/lib/rbww-system/                 按需保存应用持久状态
/var/backups/rbww-system/             本机归档，另做加密异机副本
/run/rbww-system/                     运行期锁和临时状态
```

- 服务以低权限账号启动 `/usr/lib/rbww-system/rbww-server`，网页根为 `/usr/share/rbww-system/web/`。打包前核对实际目标名和资源定位，消除对源码绝对路径、开发 SDK 和构建目录的运行依赖。若运行时依赖 `contracts/quotation/` 中的样例或公钥，按依赖清单装入 `/usr/share/rbww-system/` 下的专用目录，限制可访问的网页资源。
- 首装创建服务账号及受限配置目录。使用示例初始化本机配置，升级保留已有配置和凭据。服务使用运行角色的 `RBWW_POSTGRES_DSN`，`rbww_migrate` 仅供维护操作使用。通过 `RBWW_BACKUP_DIR` 指定归档位置。主机独立管理 PostgreSQL 数据目录、TLS 证书和密钥。服务日志进入 journal，按请求 ID 排查，隐藏凭据、请求正文和报价内容。
- 软件包负责安装单元文件。维护脚本支持中断后重试，首次安装后由运维完成配置和迁移再启用服务。升级期间维持停服，避免新程序在旧库上提前运行。移除软件包时停止相关单元并保留现场配置，彻底清除包配置时也要保护数据库、业务数据和备份。
- 需要采集时由一个实例设置 `RBWW_SHFE_ENABLED=1`，默认每小时检查。保留最近有效行情快照，区分过期、缺失及最近检查失败。备份定时器只负责数据库归档。

**浏览器草稿单独保护。** SQLite WASM 在 OPFS 按站点来源和账号分别保存目录与草稿。价格及规则仅在内存复用。服务端数据库备份无法恢复用户本机草稿。从 `http://127.0.0.1:8081` 迁至 HTTPS 域名时，先核对旧站点已保存的草稿，保留原入口及浏览器数据，待受控导出、导入和逐条复核完成后再退役旧入口。常规升级沿用同一协议、主机名和端口。

## 4. 首装、升级与回退

### 首装

以下命令以交付目录中已有示例包为前提。先比对可信发布记录中的校验值和目标系统架构，再检查包内字段、文件及依赖。

```bash
sha256sum ./rbww-system-1.0.1.deb
dpkg --print-architecture
dpkg-deb -f ./rbww-system-1.0.1.deb Package Version Architecture Depends
dpkg-deb -c ./rbww-system-1.0.1.deb
sudo apt install ./rbww-system-1.0.1.deb
dpkg-query -W rbww-system
```

1. 核对安装的包名和版本，按示例配置数据库连接、备份及 HTTPS 站点。Nginx 和 PostgreSQL 由主机独立管理，保留已有实例。
2. 新环境按受控流程执行 `/usr/lib/rbww-system/db/bootstrap/init_database.sh`，用迁移角色执行 `/usr/lib/rbww-system/db/migrate.sh`，核对迁移清单后初始化管理员。T-029 验证过迁移 011，实际迁移目标取自发布包清单。已有库按升级流程处理。
3. 执行 `sudo systemctl enable --now rbww-system.service`，先验环回，再验 HTTPS 入口。完成一次备份和隔离空库恢复演练后启用 `rbww-backup.timer`。候选频率为每日一次，升级前额外备份。

### 常规升级

1. 先在 Ubuntu 24.04 隔离环境预演跨版本安装、数据库迁移及旧版兼容性。保留上一版已验证的 deb、校验值及配套配置快照，检查新包依赖能否满足。
2. 进入维护窗口，通知用户保存草稿，暂停定时器，等待在途请求和备份结束，停止旧服务。用旧版脚本完成备份并校验归档，记录恢复点。维护期间避免服务因重启或打包脚本提前启动。
3. 例如从 `1.0.1` 升级到 `1.0.2`，执行 `sudo apt install ./rbww-system-1.0.2.deb`，核对 dpkg 已配置成功、软件包版本和配置差异。用新包的迁移脚本升级数据库，核对版本后再启动服务。
4. 仅向验证人员开放入口，按第 5 节验证后恢复流量和调度，记录包版本、配置版本和数据库状态。网页和非版本化资源重新验证缓存，账号、计价及签名响应禁用共享缓存。旧标签页提醒保存后刷新。

### 回退

| 失败位置 | 处理方式 |
|---|---|
| 校验或备份阶段 | 暂停升级，恢复原服务及原有调度。 |
| 安装中断 | 维持维护状态，检查 `dpkg --audit` 和依赖，完成包配置或恢复完整旧包，核对程序与网页配套。 |
| 新程序或网页异常，旧版兼容现有数据 | 停止服务，检查降级计划，使用上一版已验证的安装包，例如 `sudo apt install --allow-downgrades ./rbww-system-1.0.1.deb`。恢复匹配配置，复验后恢复流量。 |
| 迁移部分完成或旧版无法读取新库 | 保留现库并核对已提交的迁移，优先向前修复。需要恢复时，用对应备份版本的 `restore.sh` 恢复至已初始化的独立空库，核对账号、事件、行情和新增写入，再决定切换。 |
| 新网页已升级本机草稿格式 | 仅在旧网页能读取新格式时回退。否则保留草稿并发布兼容修复。禁止通过清空站点数据恢复。 |

## 5. 发布验证

完整用例在独立库、合成账号和隔离站点执行。目标站点只做受控探测，故障注入、迁移回退和恢复演练留在隔离环境。

| 检查 | 可复核结果 |
|---|---|
| 软件包与安装 | 在无源码树的 Ubuntu 24.04 主机上核对文件名中的版本号和包内 `Version` 均等于标签去掉 `v` 后的值，架构匹配且依赖可安装。覆盖空机首装、升级、配置保留、卸载重装、兼容降级和失败重试。数据库迁移前服务保持停止。 |
| 服务和真实入口 | 环回 `GET /healthz` 返回 200。经 HTTPS 登录并查询本人，验证数据库和会话可用。匿名访问受保护页面跳转登录，普通账号访问 `/accounts.html` 返回 403，管理员返回 200。 |
| 网页完整性 | 从同一站点加载脚本、Worker 与 SQLite WASM，WASM 类型为 `application/wasm`。浏览器实际打开 OPFS、保存并重开合成草稿，核对跨版本读写和换号隔离。 |
| 目录与计价 | 验证 `/sync/versions`、`/product/catalog`、`/pricing`。首版合成样例毛利率 20%，首项数量 20 改为 21，总价由 3,820.00 变为 3,920.00 元，计价请求累计一次。 |
| 行情与故障隔离 | 匿名访问 `/market/materials` 返回 401。登录后可区分有数据、过期和缺失。采集关闭或上游不可达时仍能登录和试算。 |
| 恢复 | 隔离环境演练一次旧版本回切和一次空库恢复，核对迁移版本、角色权限、审计、行情及草稿可读性，记录耗时。 |

## 依据与待核对项

- 设计基线为 [WORKSPACE.yaml](../WORKSPACE.yaml) 中 `git@github.com:yinzhongkai/rbww-system.git` 的 `main` 提交 `c3dd47414406170becaa928ff846ee5649c843aa`。项目经理通知的源码位置为 `tiger:/home/oops/workspace/rbww-system`。工作区声明仍写同级路径 `../rbww-system`。本稿依据 OPC 记录编写，实际主机、源码检出和安装接口待打包前核对。
- 设计依据为 [A-002 0.3](A-002-mvp-architecture-candidate.md)、[D-004 至 D-016](../DECISIONS.md#d-004确认-mvp-技术架构基线)、[T-009 数据库维护](../TASKS.md#t-009初始化迁移与备份-postgresql)、[A-004 0.1 路由复测](A-004-account-pages-retest.md#登录与路由证据)、[T-027 至 T-030](../TASKS.md#t-027产品目录同步与整单计价接口) 和 [H-007、H-008](../HANDOFFS.md#h-007提供产品版本规格和整单计价接口)。
- 2026-12-26 · 0.1 首次提出单机部署与数据隔离，原稿见 OPC 提交 `65ce05b309545eaed71b593cadb7103eb1789cf3`。
- 2026-12-26 · 0.2 按 D-017 改用 Ubuntu 24.04 的 deb 交付与产品标签命名，调整安装目录、升级和降级流程。
- 2026-12-26 · 0.3 按 D-018 统一使用数字版本生成 deb 文件名和包内版本，Git 标签保留 `v`。待核对目标 CPU、首发标签、固定站点、停服窗口、备份保留期与恢复目标。本文为部署设计，尚未构建安装包或在目标机演练。
