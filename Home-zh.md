# ⚒️ ForgeC2 — 功能介绍（中文）

**ForgeC2** 是一款自托管的开源 **命令控制（C2）框架**，面向经授权的红队演练与对抗模拟。它以**单个二进制**分发，内置 Web 控制台——服务器上只需要一个可执行文件。

- **源码与发布：** https://github.com/r0si/forgec2
- **公开落地站：** https://r0si.github.io/forgec2/
- **许可证：** MIT
- **技术栈：** Go 1.26、Gin、GORM、PostgreSQL、React + Vite

> 仅在取得系统所有人**书面授权**后使用。本 Wiki 用于介绍框架，不构成对任何系统的扫描/攻击授权。

**[English version](https://github.com/r0si/forgec2/wiki)**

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

## 1. 控制台

Web 界面嵌入在二进制内——无需单独的前端部署、无需 Node 运行时。这是一个响应式的运营控制台，包含：

- **侧边栏工作区**：beacons、listeners、events、traffic、payload 生成器、基础设施、DNS、域名前置、自动化规则、宏、BOF、脚本、工具箱、扫描器、令牌、OPSEC、横向移动、权限提升、枢纽、战利品、凭据、BloodHound、攻击规划、战役、聊天、AI、报告、资产管理、集成、标签、分组、自动标签、钓鱼、断路器、云、NTLM 中继、拓扑、代理链。
- **实时更新**通过控制台 WebSocket（不可用时优雅降级为离线状态）。
- **权限门控导航**：当角色缺少对应权限时工具会自动隐藏，自定义角色绝不会看到死链。
- **双审计视图**：防篡改审计日志与生成的报告打包器。

---

## 2. 载荷生成（Payload 工厂）

- 在浏览器里为 **Windows / Linux / macOS** 构建智能体：profile、stager、shellcode、DLL、EXE、ELF、.NET 程序集流水线。
- **注册密钥**在服务端铸造（DB 中密封行），经 `-ldflags` 注入，智能体在首次信标前就完成认证。
- **模块裁剪**：按需只编译需要的任务模块（如 `core` 极简版），缩小 payload 体积与攻击面。
- **制品签名**（ECDSA 代码签名），并可选良性导入喷洒让二进制看起来普通。
- **mTLS payload stager** 带客户端证书身份：未经认证的调用方永远拿不到 payload。

---

## 3. 传输层

内置 **9 种传输**监听器，另有 QUIC / UDP / SMB 点对点网状，并支持 **mTLS**、HTTP/2 明文（h2c）、DNS、ICMP 与 SSH 变体。每个构建可随机 TLS 指纹（JA3/JA4 观测面），智能体流量可由**可塑配置（malleable profile）**系统塑形（URI、响应头、body 变换、抖动）。

---

## 4. 后渗透与任务库

**223 个 implant 任务**，覆盖枚举、凭据访问、横向移动、持久化、防御规避、采集与外传——包括 hashcat 与 BloodHound 集成、基于 HMAC 逐块链的文件/凭据金库（防重放、防乱序）、宏流水线，以及响应信标事件的自动化规则。

---

## 5. AI 副驾

控制台里的 AI 助手可以查询智能体、组合任务计划，并通过门控工具**创建/运行/更新/删除自己的插件**。它还有一个**盲化（HMAC 令牌化）索引**的知识库与 IDF 排序搜索——运营者可以和采集的演练笔记聊天，索引数据库里不会有明文。

---

## 6. OPSEC 与操作安全

- **OPSEC 规则**（kill-date、工时、环境检查）编入生成的智能体。
- **断路器**用于外发探测、**批量导出的数据丢失防护**层。
- 危险任务类型的**双人审批**、智能体软锁定冲突、任务创建幂等键。
- **哈希链审计日志**，附 NDJSON 可验证证据导出；哈希未带密钥，其能证明的范围被诚实地划界——它**不能**宣称能detect 完整重写。

---

## 7. 供应链与更新

- **签名发布**（Ed25519），附公开验证密钥，交叉编译 Linux/Windows × amd64/arm64 归档。
- **应用内热更新**，新版本启动不健康时自动回滚。
- SHA-256 校验的交接 bundle（可选签名模式，`valid` 与 `trusted` 保持诚实区分）。
- Go + 前端 CI 钉死依赖、跑 race-detector 分片，强制**覆盖率与包体积棘轮**——静默回归无处可逃，任何一条门禁都会标红。

---

## 8. 多租户与角色

所有运营资产默认按租户隔离；**自定义角色**精确定义权限集，侧边栏隐藏无权限入口，权限门扫描**每个**服务端文件——新的 mutating 路由没有权限检查就发不出去。演示站自带一个窄权限的只读角色，演示者不需要写权限。

---

## 延伸阅读

- [README](https://github.com/r0si/forgec2/blob/main/README.md) — 快速开始与架构
- [部署文档](https://github.com/r0si/forgec2/blob/main/docs/DEPLOY.md) — 裸机、Docker 与 TLS
- [命令参考](https://github.com/r0si/forgec2/blob/main/docs/COMMAND_REFERENCE.md)
- [能力矩阵](https://github.com/r0si/forgec2/blob/main/docs/CAPABILITY_MATRIX.md)
- [插件编写](https://github.com/r0si/forgec2/blob/main/docs/PLUGIN_AUTHORING.md)
