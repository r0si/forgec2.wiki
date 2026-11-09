# ⚒️ ForgeC2 — 功能介绍

**English version: [ForgeC2 Feature Tour](Home)**

**ForgeC2** 是一款自托管的开源 **命令控制（C2）框架**，面向经授权的红队演练与对抗模拟。它以**单个二进制**分发，内置 Web 控制台——服务器上只需要一个可执行文件。

- **源码与发布：** https://github.com/r0si/forgec2
- **公开落地站：** https://r0si.github.io/forgec2/
- **许可证：** MIT
- **技术栈：** Go 1.26、Gin、GORM、PostgreSQL、React + Vite
- **数据库：** PostgreSQL（自 v2.8 起是唯一受支持的后端）
- **默认端口：** 8000（HTTP 控制台，首次启动自签 HTTPS）

> 仅在取得系统所有人**书面授权**后使用。本 Wiki 用于介绍框架，不构成对任何系统的扫描/攻击授权。

## 一览

| | ForgeC2 |
|---|---|
| 打包方式 | 单个二进制，内置 Web UI |
| Web 控制台 | 内置（React + Vite） |
| Implant 任务 | 223 |
| 传输层 | 9 种，另有 QUIC/UDP/SMB P2P |
| Payload 工厂 | 浏览器内、服务端交叉编译 |
| AI 副驾 | 内置 |
| 更新路径 | 签名、在应用内更新、失败自动回滚 |
| 许可证 | MIT |

---

## 0. 快速开始

拉取已发布的容器镜像——不需要本地 Go/Node 工具链或源码构建：

```bash
docker pull ghcr.io/r0si/forgec2:edge
```

先按 [`config.example.yaml`](https://github.com/r0si/forgec2/blob/main/config.example.yaml) 准备可写的 `/data/config.yaml`，把 `/data` 持久化（数据库与密钥），并设置 `FORGEC2_DATA_DIR=/data`。镜像面向 Linux amd64（Docker Desktop 请用 Linux 容器）。保持 TLS 开启，并把控制台只绑 localhost 或可信管理网络。

---

## 1. 架构

```
                    ┌─────────────────────────────────────────────────────────────┐
  运营者 ─────────►│ ForgeC2 服务端（单个二进制，单个端口 8000）                   │
                    │                                                             │
                    │  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
                    │  │   Web 界面    │  │   REST API   │  │   信标端点       │  │
                    │  │ React + Vite │  │  Gin + WS    │  │                 │  │
                    │  │  （内嵌）     │  │    + AI      │  │                 │  │
                    │  └──────────────┘  └──────────────┘  └─────────────────┘  │
                    │                                                             │
                    │ PostgreSQL · 插件 · 脚本引擎 · OPSEC 规则                    │
                    │ 构建队列 ──► 交叉编译 implant                                │
                    └──────────────────────────────┬──────────────────────────────┘
                                                   │
                 HTTP(S) · WSS · gRPC · mTLS · H2C · TCP · DNS · ICMP · SSH
                                                   │
                    ┌──────────────────────────────▼─────────────────────────────┐
                    │ Windows / Linux / macOS implant（+ P2P 网状）              │
                    └────────────────────────────────────────────────────────────┘
```

### 各部分如何拼起来

- **服务端二进制**嵌入了 React 控制台（Go `embed` 内嵌 `internal/webdist/dist`）、REST API、信标端点、payload 构建队列与插件运行时——一个进程、一个端口。
- **PostgreSQL** 是唯一受支持的后端（自 v2.8 移除 SQLite）。所有迁移带版本号并在启动时执行；安全关键 handler 由前端门禁套件的静态扫描守护（route-auth、tenant-scope、owner-scope、tx-queries、error-sanitization 等）。
- **Payload 生成**在服务端完成：工厂在构建队列中交叉编译 implant，构建任务完成后才下发制品。
- **WebSocket** 承载控制台实时状态（在线智能体、任务推送、通知）。当网关挡住它时，控制台立刻显示 `Offline`（健康探针验证）并改走轮询，不会卡死。
- **AI 副驾**紧邻 API：能查询智能体、组合计划，并通过门控工具编写插件。

---

## 2. 运营控制台（全部 40 个侧栏页面）

控制台共 43 个路由页面，按工作流组织：

### 运营

- **仪表盘** — 演练总览：按状态的智能体数、舰队地图、近期事件、系统指标。
- **Beacons**（`/agents`）— implant 舰队表，每个智能体有详情页：文件、交互式终端（xterm）、持久化管理、截屏、令牌实验室、流量视图、任务历史。
- **Listeners** — 按传输层创建/编辑/禁用监听器 profile，并生成端点字符串。
- **Events**（`/events`）— 演练时间线：check-in、任务结果、提权事件、真实过程；每条事件都链到智能体。
- **Traffic** — 按智能体检查流量与 payload 放置。
- **Payload 生成器** — profile、格式（EXE/DLL/PS1/ELF/macOS）、图标、持久化选项、模块选择、构建队列、制品下载。
- **基础设施** — ACME（Let's Encrypt）开通、证书管理、域名前置 UI。
- **DNS** — DNS listener + zone 记录。
- **域名前置** — 前置域名列表与健康探测（TLS 拦截式 CDN）。

### 深入打透

- **自动化规则** — 事件触发动作：创建任务、设置 sleep、通知、运行宏、webhook。
- **宏** — 多步命令流水线，逐步重试。
- **脚本** — JavaScript（goja）自动化沙箱。
- **工具箱** — 常用运营工具。
- **扫描器** — 经智能体编排的端口/服务扫描。
- **令牌** — 令牌窃取/生成/还原实验室。
- **OPSEC** — 环境 profile 与编入生成智能体的 guardrails（kill-date、工时）。
- **横向移动**、**权限提升**、**枢纽** — 红队工作台。
- **Loot** — 采集的证据金库。
- **凭据** — 带去重键的凭据库、保险库与哈希视图。
- **BloodHound** — 采集结果的摄取与查询 UI。
- **攻击规划** — MITRE ATT&CK 覆盖图与行动流。
- **战役** — 多智能体演练，截止可执行。
- **聊天** — 运营者互聊。
- **AI** — 副驾、知识库、附件与审批流。
- **报告** — 生成的报告打包器（带哈希的可导出 bundle）。
- **资产** — 资产管理。
- **集成** — Webhook / 通知投递。
- **设置** — 用户、角色（自定义）、安全、TLS、profile、备份。
- **标签 / 分组 / 自动标签** — 智能体贴标签与分组（含创建者归属）。
- **钓鱼** — 模板、战役、捕获与公开落地页。
- **断路器** — 外发探测熔断。
- **云** — 云凭据采集。
- **NTLM 中继** — 中继状态与会话。
- **拓扑** — 网络图。
- **代理链** — 多跳前置。

### 信息设计

- **深/浅色主题**、英中双语、WCAG 友好（标签、角色、焦点环），手机宽度无页面溢出；CI 对真实 UI 做视觉回归基线检查。

---

## 3. Payload 工厂详解

- **注册密钥在服务端铸造**：DB 里的一行密封记录会绑定到第一个用它注册的智能体。注入通过 `-ldflags` 完成，密钥在明文下永远不出现在构建命令行上。也可通过 CLI：`mint-reg-secret`（可绑定租户，让智能体落到指定租户）。
- **格式**：Windows EXE/DLL、PowerShell、Linux ELF、macOS 二进制、shellcode、Donut、one-liner，以及 .NET 程序集流水线。内置自定义图标与 JPG 双扩展名伪装。
- **模块裁剪**（`docs/AGENT_MODULES.md`）：只编译需要的模块——比如 `core` 极简版，把 payload 体积与攻击面最小化。
- **TLS 指纹（JA3/JA4）**：构建时的可选项。`stable`（默认）保持固定的 Chrome Auto ClientHello；
  「每次连接随机化」会在每次握手换用真实浏览器 profile；也可以直接固定一个 profile
  （`chrome`、`firefox`、`safari`、`edge`、`ios`、`android`、`360`、`qq`）。JA3 与 JA4 都由同一个
  ClientHello 推导，所以一个选项会同时改变两个哈希——客户端无法只随机化其中一个而让另一个保持稳定。
- **制品签名**：ECDSA 代码签名流程，密钥可插拔。
- **良性导入喷洒**，让 PE 制品融入环境。
- **mTLS payload stager** 内嵌客户端证书身份；拉取要求认证（beacon key），未经认证的调用方永远拿不到 payload。
- 构建任务排队、可审计，构建出错会回滚。

---

## 4. 传输层（9 + P2P）

| 传输 | 状态 | 说明 |
|---|---|---|
| HTTP(S) | Core | 所有平台的默认路径 |
| TCP | Core | 原始 socket listener |
| DNS | Hardened | DoH/DoT 字段、分片查询 |
| WSS | Hardened | 持久 WebSocket、二进制帧、keepalive |
| gRPC | Hardened | `grpcs://` TLS + keepalive；带客户端 CA 的 mTLS |
| SSH | Experimental | 凭据与主机密钥钉死 |
| ICMP | Hardened | 信封拆到 Echo  payload |
| UDP | Experimental | 一个数据报一次信标 |
| QUIC | Experimental | TLS 1.3，ALPN `h3`/`fc2`，流帧 |
| mTLS / H2C | Experimental | 仅渲染在生成表单上 |
| SMB P2P | Hardened | Windows 命名管道 / Unix socket |

- **Malleable 可塑配置**按部署形状改变 URI、响应头、body 变换与响应抖动。
- **每构建 TLS 指纹 profile** 随机化可观测的 JA3/JA4 表面。
- **P2P 网状**通过父子关系把智能体串成链（Windows 命名管道 / Linux Unix socket）。
- **外部 C2** 经 Discord/Slack 桥作为无外传控制通道。

---

## 5. 后渗透任务库（223 个任务）

teamserver 和 agent 共用同一张注册表 spec——控制台上看到的，就是智能体能跑的。代表性分组：

- **访问** — shell、PowerShell、execute-assembly、BOF、PowerPick、PE/CLR 加载、令牌窃取/生成/还原、凭据、mimikatz、kerberoast、DCSync。
- **横向移动** — WMI、WinRM、PsExec、PwH、PtT、SMB/TCP 中继、SOCKS5、端口转发、NTLM 中继。
- **持久化** — 注册表、计划任务、启动项、WMI、服务、COM 劫持、IFEO。
- **规避** — AMSI/ETW 绕过、VEH unhooking、硬件断点、sleep mask、沙箱检测。
- **监视** — 截屏、实时桌面、窗口标题 keylog、录制、剪贴板、远程输入。
- **侦察** — cookie 导出、VPN/WiFi 凭据、端口扫描、进程树、OS/域发现。
- **文件传输** — 逐块 HMAC 链传输，防重放、防乱序；被拒的 chunk 绝不重置链（防投毒传输）。
- **工作流** — 跨智能体的多步流水线，逐步重试并支持宏。

每个任务 × 每 OS 的完整矩阵（含 C implant 差异）在 [`docs/CAPABILITY_MATRIX.md`](https://github.com/r0si/forgec2/blob/main/docs/CAPABILITY_MATRIX.md)，由任务注册表生成——仓库里的表始终与代码实际交付一致。

---

## 6. AI 副驾

- **Provider 无关**：DeepSeek、OpenAI、Claude 或任何 OpenAI 兼容模型，在设置里配置。
- **上下文窗口预算**保证长演练不超模型上限。
- **四个门控工具**让助手端到端地作者自己插件：
  - `create_plugin`（写操作，需要审批）——写 manifest + 入口、校验、注册；不执行。
  - `run_plugin`（写操作，需要审批）——执行命令插件。
  - `update_plugin` — 改写自己作者的包入口、patch 增补版本、重新注册。
  - `delete_plugin`（破坏性，需要审批）——注销。
- **知识库**：上传的内容被切片、静态加密，并以**盲化 HMAC 令牌**索引（DB 里不存明文索引），PostgreSQL 上用 **trigram（pg_trgm）索引 LIKE**，并以 **IDF 加权排序**让独特词排第一。
- 附件 IDOR 防护与全链路租户隔离。

---

## 7. OPSEC 与操作安全

- **OPSEC 规则**编入生成的智能体：kill-date、工时、环境检查（威胁评分、蜜罐信号）。
- **断路器**在目标看起来已烧毁时停止外发探测。
- 危险任务的**双人审批**，审批人必须与创建人不同。
- **软锁定冲突**（soft-lock）与任务创建**幂等键**，一次动作不会因为重试变成两次。
- **哈希链审计日志**（`auditEntryHash`，`PrevHash` → `EntryHash`）：能 detect **部分**篡改（一行被改、一行被删、链接被改写）。哈希未带密钥、算法公开，所以**故意不宣称**能 detect 完整重写——那需要 keyed MAC 或外部锚定。 purge 会留一条标记记录；验证只在窗口开头 id 序列有缺口时接受断 discontinuity；导出以 NDJSON 输出每个 hashed 字段 + 两个哈希，支持离线第三方验证。
- **只读演示**自带窄权限 observer 角色和只读网关：业务写、信标端点、WebSocket 升级都会被拒。

### 登录日志：谁、从哪来、什么时候

`/audit` 的第二个标签页 **登录日志（Login log）** 专门回答完整审计流里被淹没的问题：

- **列**：时间（RFC3339，UTC）、用户、IP、**地区**（国家 + provider 解析出的城市，如 `中国 · 北京`；
  回环地址显示「本地 / 内网」）、结果、说明；支持用户模糊筛选、成功/失败筛选、服务端分页。
- **导出本页 CSV**：把当前页（时间、用户、动作、IP、国家、城市、结果、说明）导出，复用审计导出的引号转义与
  公式注入中和；文件名带时间戳，同一天导出两次不会互相覆盖。
- **表格上方的 24 小时汇总**：成功数、失败数、独立来源 IP 数，以及按**地区**（国家 + 城市）聚合的
  `失败/成功` 徽章 —— 一眼能看出是不是有人在撞库，不必逐行读。汇总是**辅助信息**：聚合失败只写 warning，
  绝不隐藏事件列表。
- **审计链仍是唯一事实来源**：接口要求 `audit.read`，并像审计页一样按租户隔离；只返回
  `login` / `login_failed` / `logout`（白名单而非模式匹配），未来新增的审计动作不会混进认证视图。
- **国家放在独立缓存表**（`login_geos`，按 IP 主键、7 天 TTL），**不写审计行**：审计是哈希链，
  插入后再回填国家会破坏它本来要保护的链。解析同样不放在请求路径上 —— 面板只读缓存、把未命中的 IP 入队，
  由单个后台 worker 限速补齐，补齐前显示「未知（解析中）」。
- **外发是显式开关**：国家解析需要 `server.geoip_enabled: true`；依次尝试 ip-api.com、ip.zxinc.org
  （UTF-8、无共享配额，让无法访问前者的网络仍然可用）、ip.taobao.com；被限流的 provider 退避 2 分钟；
  开关关闭时**完全不发请求**。**同一条链**也用于解析智能体上线 IP 的国家/坐标列；只有 ip-api.com 提供
  坐标，所以回退 provider 的答案只更新国家/城市，不会把地图标记移动到 (0,0)。
- **公开演示可见**：demo observer 持有 `audit.read`，审计页和登录日志是演示的一部分 —— 访客能看到
  登录记录（时间、用户、IP、国家），包括其他访客和运营者的。这是「可观测性本身就是卖点」的演示站
  故意接受的取舍。

---

## 8. 供应链与更新

- **签名发布**（Ed25519），公开验证密钥；tag 构建没有签名密钥会 fail closed。
- **交叉编译发布归档**（Linux/Windows × amd64/arm64），附 `.sha256`、分离 `.sig` 与 SBOM。
- **热更新可验证**：服务端下载对应资产，校验 checksum 和签名，快照数据库，经生成的 restarter 重启，并把结果记入 `.update/last`。启动不健康会自动回滚到上一个二进制。并发更新返回 `409`。
- **13 个 CI job**：vet、golangci-lint（含 gosec，钉死 `v2.14.0` 二进制）、govulncheck、gitleaks、race detector、Windows agent-logic 测试、fuzz、C implant 构建、Docker、API smoke、Go agent E2E、前端门禁、Live UI E2E。
- **静态门禁**——CI 里一组定制结构检查（route-auth、tenant-scope、owner-scope、tx-queries、error-sanitization、command separators、task docs、MITRE coverage、runtime paths、docker context、nav permissions、discarded results、HTTP status、guarded clients、goroutine recovery、test stdio、etag、docs drift）。每个门禁都源于该类 bug 真实手控发货过一次。
- **双边覆盖率棘轮**，随新增测试一起抬高；也有首屏 bundle 预算，防止路由 chunk 泄回入口。

---

## 9. 多租户与角色

- 所有运营资产默认**按租户隔离**；当表没有 tenant 列时按关系隔离（agent 状态事件、一-shot 任务经 agent；脚本、钓鱼资产、工作流经创建者），**绝不**只靠身份。
- **自定义角色**定义精确权限集，侧边栏隐藏无权限入口。
- **权限门**扫描每个服务端文件——新的 mutating 路由没有权限检查或文档化公开例外就发不出去。
- 内置角色（`admin`、`user`、`demo-observer`）是默认值；演示站自带一个窄只读角色，公开演示者不需要写权限。
- 交接 bundle（`summary.md`、`timeline.md`、`tasks.csv`、`audit.ndjson`、`agents.json`、`credentials.json`、`iocs.json`、`plugins.json`、`MANIFEST.json`）由 hashing writer 按成员逐个 SHA-256；签名是可选的，且 `signature.valid` 与 `trusted` 被刻意区分。

---

## 10. 配置与部署

所有配置在单个 YAML 里——[`config.example.yaml`](https://github.com/r0si/forgec2/blob/main/config.example.yaml) 是参考：

| Key | 用途 |
| --- | --- |
| `server.port` / `server.tls_enabled` | 监听地址与 TLS 终止（首次启动自签证书自动生成） |
| `server.allowed_origins` / `cookie_domain` | 跨主机/跨域部署 |
| `implant.default_interval` / `default_jitter` | 信标节拍默认值 |
| `implant.default_skip_tls` | 构建时智能体跳 TLS |
| `ai.provider` / `api_key` / `model` | AI 助手后端 |
| `rate_limit.login.*` | 登录防爆破 |
| `server.geoip_enabled` | 登录 IP（以及信标 IP）国家解析的开关：依次 ip-api.com、ip.zxinc.org、ip.taobao.com。默认关闭，关闭时不发任何外发请求 |

密钥（JWT、beacon key、loot/ext-c2/backup/credential/CSRF）首次启动自动生成，0600 写回到同一文件，并可从控制台命令 `reload` 热加载；控制台保存不会删除它不认识的 key（未知 key 保全）。

部署方式：

- **Docker**：已发布的 `ghcr.io/r0si/forgec2:edge` 镜像（仓库里有 `docker-compose.yml`）或发布归档。
- **裸机**：单二进制 + PostgreSQL。
- **反代**：服务端绑定可配置地址、自己终止 TLS；前面接 nginx 可选，[`docs/DEPLOY.md`](https://github.com/r0si/forgec2/blob/main/docs/DEPLOY.md) 有覆盖。

### 备份与日志（运营知识）

- 服务端内置备份只支持 SQLite，在 PostgreSQL 下会拒绝运行——所以演示环境用 `pg_dump`：见 [`deploy/demo/README.md`](https://github.com/r0si/forgec2/blob/main/deploy/demo/README.md) 的脚本命令与 cron 行。
- 容器日志被 docker 上限（`max-size 10m × 3`）；nginx 网关的 access/error 日志由仓库自带的 logrotate 策略（`deploy/demo/logrotate.conf`）覆盖。

---

## 11. 插件编写

插件（命令/钩子/报告）是带 `manifest.yaml` + 入口文件的包，支持解释器：python、python3、powershell、pwsh、bash、sh、go、wasm。

- 构造合法脚手架：`go run ./cmd/plugin-init -name <name> -type <command|hook|report> -interpreter <interp> -dir <dir>`
- 校验并执行：`go run ./cmd/plugin-check <dir> -run`
- 签名：`PLUGIN_SIGNING_KEY=<seed> go run ./cmd/sign-plugin <dir>`（`-gen` 生成密钥）
- AI 副驾可用上面四个门控工具端到端作者插件。
- 完整契约：[`docs/PLUGIN_AUTHORING.md`](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_AUTHORING.md) 与 [`docs/schemas/plugin-manifest.schema.json`](https://github.com/r0si/forgec2/blob/main/docs/schemas/plugin-manifest.schema.json) 的 JSON Schema。

---

## 12. 横向对比

| | **ForgeC2** | Sliver | Mythic | Havoc | Cobalt Strike |
|---|---|---|---|---|---|
| **打包** | 单二进制，内嵌 Web UI | Server + CLI 客户端 | Docker Compose 栈 | Teamserver + Qt 客户端 | Java teamserver + 桌面客户端 |
| **Web 控制台** | ✅ 内置 | ❌ | ✅ | ❌（Qt 桌面） | ❌（桌面） |
| **传输** | 9 种内置 + QUIC/UDP/SMB P2P | mTLS、WireGuard、HTTP(S)、DNS | 通过可安装 C2 profile | HTTP(S)、SMB、External C2 | HTTP(S)、DNS、SMB、TCP |
| **Payload 构建** | 服务端交叉编译 | 服务端 Go 编译 | 按智能体容器化 | Teamserver | Artifact Kit 插件 |
| **AI 副驾** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **更新路径** | 签名、应用内更新、失败回滚 | 手动替换 | `mythic-cli` 仅检查 | 手动 | 厂商更新器 |
| **许可证** | MIT | GPL-3.0 | BSD-3-Clause | GPL-3.0 | 商业 |

*2026 年 10 月的结构比较，取自各项目的公开文档。比较的是打包与交付，不是 tradecraft 或检测率。*

---

## 延伸阅读

- [README](https://github.com/r0si/forgec2/blob/main/README.md) — 快速开始与架构
- [部署文档](https://github.com/r0si/forgec2/blob/main/docs/DEPLOY.md) — 裸机、Docker、TLS、升级
- [命令参考](https://github.com/r0si/forgec2/blob/main/docs/COMMAND_REFERENCE.md) — 每个任务类型与参数
- [能力矩阵](https://github.com/r0si/forgec2/blob/main/docs/CAPABILITY_MATRIX.md) — 任务 × OS 可用性
- [插件编写](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_AUTHORING.md) — manifest、tire 与签名
- [插件分层](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_TIERS.md) — 配额与沙箱
- [智能体模块](https://github.com/r0si/forgec2/blob/main/docs/AGENT_MODULES.md) — 构建时按模块包含/排除
- [ARCHITECTURE](https://github.com/r0si/forgec2/blob/main/ARCHITECTURE.md) — 请求路径、存储、构建流水线
- [AUDIT](https://github.com/r0si/forgec2/blob/main/docs/AUDIT_INTEGRITY.md) — 哈希链证明什么、不证明什么
- [CHANGELOG](https://github.com/r0si/forgec2/blob/main/CHANGELOG.md) — 更新日志
- [SECURITY](https://github.com/r0si/forgec2/blob/main/SECURITY.md) — 漏洞披露
- [CONTRIBUTING](https://github.com/r0si/forgec2/blob/main/CONTRIBUTING.md) — 构建、测试与发布约定
