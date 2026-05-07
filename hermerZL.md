# Hermes Agent 命令速查表（中文备注版）

> 安装位置：`D:\aigongju\hermes-agent`  
> 配置目录：`D:\aigongju\hermes-home`  
> 启动包装：`D:\aigongju\hermes.cmd`（已加入 PATH，新终端可直接打 `hermes`）  
> 当前版本：v0.13.0（2026.5.7）

---

## 🟢 日常最常用（90% 时间就用这几个）

| 命令 | 中文备注 | 例子 |
|---|---|---|
| `hermes chat` | 进入交互式聊天，最常用 | `hermes chat` |
| `hermes -z "问题"` | 一次性问答（脚本/管道适用） | `hermes -z "总结这个仓库"` |
| `hermes setup` | 交互式向导（首次配置/换模型） | `hermes setup` |
| `hermes dashboard` | 启动 Web UI 仪表盘 | `hermes dashboard` |
| `hermes status` | 看所有组件状态 | `hermes status` |
| `hermes doctor` | 健康体检（出问题先跑这个） | `hermes doctor` |
| `hermes --version` | 看版本号 | `hermes --version` |
| `hermes update` | 升级到最新版 | `hermes update` |

---

## 🟡 模型 / 认证（配置 LLM provider 用）

| 命令 | 中文备注 |
|---|---|
| `hermes model` | 选默认模型 + provider |
| `hermes login` | 登录某个 provider（OAuth 类，比如 Nous Portal） |
| `hermes logout` | 退出某 provider 登录 |
| `hermes auth` | 管理多个 provider 凭据池 |
| `hermes fallback` | 设备用 provider（主模型挂了自动切） |
| `hermes config` | 查看/修改配置文件 |

---

## 🟣 消息平台（让机器人接 IM）

| 命令 | 中文备注 |
|---|---|
| `hermes gateway` | 消息网关总管理（启动/停止 IM 桥） |
| `hermes whatsapp` | 配 WhatsApp 集成（扫码配对） |
| `hermes slack` | 配 Slack 集成 |
| `hermes pairing` | 管理 DM 配对码（用户授权） |
| `hermes webhook` | 管理动态 webhook 订阅 |

> 💡 Telegram / 飞书 / 邮件这些不用单独子命令，**直接编辑 `D:\aigongju\hermes-home\.env`** 填 token 后 `hermes gateway start` 就行。

---

## 🔵 自动化（让 Hermes 帮你定时干活）

| 命令 | 中文备注 |
|---|---|
| `hermes cron` | 定时任务管理（每天 8 点总结邮件这种） |
| `hermes hooks` | 管理 shell 钩子脚本 |
| `hermes kanban` | 多人协作看板（任务/链接/评论） |

---

## 🟠 能力扩展（让 Agent 变聪明）

| 命令 | 中文备注 |
|---|---|
| `hermes skills` | 技能库（搜索/安装/管理 — 这个是 Hermes 的招牌特性） |
| `hermes plugins` | 插件管理（装/更新/卸载） |
| `hermes curator` | 后台技能维护守护进程（自动整理学到的技能） |
| `hermes tools` | 配置每个平台启用哪些工具 |
| `hermes mcp` | MCP 服务器管理（也能让 Hermes 当 MCP server） |
| `hermes memory` | 配置外部记忆 provider |

---

## ⚪ 会话与历史

| 命令 | 中文备注 |
|---|---|
| `hermes sessions` | 会话历史管理（列出/重命名/导出/删除） |
| `hermes insights` | 用量统计与分析报表 |
| `hermes logs` | 查看/筛选日志 |

---

## 🟤 备份 / 维护 / 故障

| 命令 | 中文备注 |
|---|---|
| `hermes backup` | 把 ~/.hermes/ 打包备份 |
| `hermes import` | 从备份 zip 恢复 |
| `hermes dump` | 导出诊断摘要（找官方求助用） |
| `hermes debug` | 上传日志和系统信息给官方 |
| `hermes uninstall` | 卸载 Hermes |

---

## ⚫ 进阶 / 偶尔用

| 命令 | 中文备注 |
|---|---|
| `hermes claw` | OpenClaw 迁移工具 |
| `hermes profile` | 多 profile 管理（多个隔离实例） |
| `hermes acp` | 作为 ACP（Agent Client Protocol）服务器跑 |
| `hermes completion` | 输出 shell 自动补全脚本（bash/zsh/fish） |

---

## 🔧 全局参数（任何子命令前都能加）

| 参数 | 中文备注 |
|---|---|
| `-m MODEL` / `--model` | 临时换模型，例如 `-m anthropic/claude-sonnet-4.6` |
| `--provider PROVIDER` | 临时换 provider，例如 `--provider openrouter` |
| `-t TOOLSETS` / `--toolsets` | 启用哪些工具集，例如 `-t web,terminal,skills` |
| `--skills SKILLS` | 预加载哪些技能 |
| `--resume SESSION` | 恢复指定 session 继续聊 |
| `--continue` / `-c` | 继续上一次 session |
| `--worktree` | 在 git worktree 里跑（隔离工作区） |
| `--yolo` | 自动批准所有工具调用（**慎用**） |
| `--accept-hooks` | 自动接受钩子脚本 |
| `--ignore-user-config` | 忽略 USER.md 个性化配置 |
| `--ignore-rules` | 忽略 AGENTS.md 规则 |
| `--tui` | 用 TUI 终端图形界面 |
| `--dev` | 开发者模式 |
| `-z PROMPT` / `--oneshot` | 单次模式，只输出最终结果（管道/脚本好用） |

---

## 📝 5 个最实用的"复合用法"示例

```powershell
# 1. 用 TUI 图形界面进入聊天（比纯 CLI 好看）
hermes chat --tui

# 2. 临时指定模型 + 工具集
hermes chat -m "anthropic/claude-sonnet-4.6" -t "web,terminal,skills"

# 3. 单次模式：让它读个文件并总结，结果直接打印
hermes -z "帮我总结 D:\qianduan20260309\XFQX\README.md" --skills writing

# 4. 继续上次的会话
hermes chat -c

# 5. 列出所有定时任务
hermes cron list
```

---

## 🚀 第一次上手 3 步走

```powershell
# Step 1: 配置 provider 和 API key（首次必跑）
hermes setup

# Step 2: 验证一切正常
hermes doctor

# Step 3: 开聊
hermes chat
```

或者直接进 Web UI：

```powershell
hermes dashboard
```

---

## 📂 关键路径速查

| 路径 | 作用 |
|---|---|
| `D:\aigongju\hermes-agent\` | 程序代码、venv、node_modules |
| `D:\aigongju\hermes-home\config.yaml` | 主配置（模型、终端后端、压缩策略） |
| `D:\aigongju\hermes-home\.env` | API key / token / 各类密钥 |
| `D:\aigongju\hermes-home\skills\` | 已安装的技能 |
| `D:\aigongju\hermes-home\sessions\` | 历史会话记录 |
| `D:\aigongju\hermes-home\memories\USER.md` | 个人记忆（USER 偏好） |
| `D:\aigongju\hermes-home\SOUL.md` | Agent 人格设定 |
| `D:\aigongju\hermes-home\logs\` | 运行日志 |
| `D:\aigongju\hermes-home\backups\` | 备份 zip 存放处 |
| `D:\aigongju\hermes-home\cron\` | 定时任务定义 |

---

## ⚠ 注意事项

1. **首次必须 `hermes setup`**：不配 API key 任何 chat 都报错  
2. **Windows 必须经 WSL2**：`hermes.cmd` 已经自动包装好了，直接用就行  
3. **Telegram bot token 不能两个程序共用**：openclaw 和 Hermes 不要同时挂同一个 token  
4. **新终端才能识别 PATH**：改完环境变量必须开新窗口  
5. **`--yolo` 会跳过所有确认**：跑陌生指令前慎用  
