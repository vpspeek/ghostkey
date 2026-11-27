# GhostKey — 让 API Key、SSH 私钥与 Git 凭据远离 LLM 上下文

[English](./README.md) | [简体中文](./README_ZH.md)

[![Platform: Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0a6e5c.svg)](https://ghostkey.link/zh/#download)
[![Protocol: MCP](https://img.shields.io/badge/Protocol-MCP%20(stdio)-0a6e5c.svg)](https://ghostkey.link/zh/docs/)
[![Telemetry: Zero](https://img.shields.io/badge/Telemetry-零遥测-0a6e5c.svg)](https://ghostkey.link/zh/privacy/)
[![Website](https://img.shields.io/badge/官网-ghostkey.link-0a6e5c.svg)](https://ghostkey.link/zh/)

**GhostKey** 是面向 Windows 的本地凭据保险库与 MCP 安全执行边界。让 **Cursor**、**Claude Code**、**Antigravity** 等 stdio MCP 客户端通过别名安全执行真实 **HTTP API 请求**、**SSH 运维与文件上传**、**Git 操作** 以及 **远端 MCP 上游中继**——原始密钥、密码与私钥始终封存在本机，绝不进入模型上下文。

---

## 工作架构

```text
+-----------------------------------+        +------------------------------------------+
| AI / MCP 客户端                   |        | GhostKey 本地守护进程 (Windows)          |
| (Cursor / Claude Code /           |  Pipe  |                                          |
|  Antigravity)                     +------->+  1. 校验配对客户端令牌与策略             |
|                                   |        |  2. 高风险操作弹出人工审批确认           |
| 仅可见别名：                      |        |  3. 在内存中解封本地凭据                 |
|  - api_request(service="prod")    |        |     (Windows 凭据管理器 / DPAPI)         |
|  - server_exec(server="web-01")   |        |  4. 执行 HTTPS / SSH / Git / MCP 请求    |
|  - git_exec(repo="app-repo")      |        |  5. 返回前自动脱敏擦除敏感串             |
+-----------------------------------+        +------------------------------------------+
                                                                  |
                                                                  v
                                                 API 接口 / SSH 服务器 / Git 远程仓库
```

---

## 下载与校验 (Windows 10 / 11 x64)

- **Windows 安装包 (6.9 MB)**：https://ghostkey.link/downloads/GhostKey_x64-setup.exe
- **便携版 ZIP (9.8 MB)**：https://ghostkey.link/downloads/GhostKey-portable.zip
- **SHA-256 校验文件**：https://ghostkey.link/downloads/SHA256SUMS.txt

官方网站：https://ghostkey.link/zh/ · 使用文档：https://ghostkey.link/zh/docs/ · 安全专栏：https://ghostkey.link/zh/blog/

---

## 传统明文 `.env` / `mcp.json` vs GhostKey

| 风险点 | 明文 `.env` / `mcp.json` | GhostKey |
| --- | --- | --- |
| LLM 上下文与提示词 | AI 可直接读取配置文件或环境变量中的密钥 | AI 只看到别名（如 `prod-api`、`web-01`、`app-repo`） |
| 终端输出与异常回显 | `Authorization` 请求头或密钥可能打印到对话 | 自动识别并脱敏替换已知密钥与 PEM 私钥块 |
| SSH 私钥 (`~/.ssh`) | Shell 工具可直接读取原始私钥文件 | Ed25519 私钥由 DPAPI 封存，主机指纹固定校验 |
| GitHub PAT / 部署密钥 | 宽权限 Token 直接暴露给终端环境 | `git_exec` 使用按仓库隔离的本地密封部署密钥 |
| 服务器 `.env` 部署 | 模型修改服务端配置时必须知道明文密码 | `server_put` 通过 `secret_injections` 在上传前内存注入 |
| 高危命令执行 | 缺乏命令级人工确认边界 | 支持审批策略、180 秒超时自动拒绝及本机身份复核 |

---

## 快速配置 MCP

在 GhostKey「**连接 AI**」页创建配对客户端，将生成的配置粘贴到 Cursor、Claude Code 或 Antigravity：

```json
{
  "mcpServers": {
    "ghostkey": {
      "command": "C:\\Path\\To\\ghostkey-mcp.exe",
      "args": [],
      "env": {
        "GHOSTKEY_CLIENT_NAME": "cursor",
        "GHOSTKEY_TOKEN": "<配对客户端令牌>"
      }
    }
  }
}
```

配置完成后在 AI 客户端调用 `list_targets` 即可查看已启用的别名。

---

## 核心工具与审批机制

- **`list_targets`** — 列出当前客户端可见的 HTTP API、SSH、Git 与 MCP 上游别名。
- **`api_request`** — 本地注入认证头并发送 HTTP/HTTPS 请求（支持 `GET`/`HEAD` 自动放行，写入请求默认审批）。
- **`server_exec`** — 在已固定主机密钥指纹的 SSH 服务器上执行 argv 命令。支持 **Safe**、**Custom**（精确 argv 模板）、**YOLO**（普通命令与普通上传自动放行，破坏性命令及 `/etc/`、`/.ssh/`、`authorized_keys`、`sudoers` 等敏感路径仍需审批）与 **Off** 模式。
- **`server_put`** — 上传文件（`<= 256 KiB`），校验 SHA-256，并支持通过 **`secret_injections`** 在本地内存中将占位符替换为密封凭据后再上传。
- **`git_exec`** — 执行 `status`、`log`、`diff`、`fetch`、`pull`、`commit`、`push` 与 `tag`，全程不向模型暴露 Git 凭据。
- **远端 MCP 上游中继** — 在 GhostKey 统一托管远端 MCP 地址与鉴权密钥，客户端只需设置 `GHOSTKEY_UPSTREAM` 即可中继调用。

所有待审批请求超过 **180 秒**自动拒绝。对「生产 / 资金」级别目标可开启 **Windows Hello** 在场复核（在未启用 Windows Hello 的设备上自动回退为本地 Windows 账户密码校验，不存储密码）。

---

## 版本对比（100% 离线验签）

| 功能配额 | 免费版 (Free) | 专业版 (Pro · 一次买断) |
| --- | --- | --- |
| HTTP API 服务 | 3 个 | 不限 |
| SSH 服务器 | 3 台 | 不限 |
| Git 仓库 | 2 个 | 不限 |
| MCP 客户端 | 2 个 | 不限 |
| `.lic` 离线校验 & 零遥测 | 包含 | 包含 |

获取 Pro 许可：https://ghostkey.link/zh/pricing/ · 隐私政策：https://ghostkey.link/zh/privacy/
