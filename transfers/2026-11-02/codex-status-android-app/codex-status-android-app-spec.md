# Codex 任务完成通知 — 安卓 App 开发规格

- 版本：`1.0`
- 日期：`2026-11-02`
- 适用对象：负责开发安卓 App 的本地 Agent
- 服务端实现：`/mnt/share/z00937950/tools/codex-status/`
- 手机传输通道：ntfy（`https://ntfy.sh`）
- 服务器：101 / 139 / 140 / 103 共享盘上的 Codex 会话

---

## 1. 背景

服务器上的 Codex CLI 会话在共享盘 `CODEX_HOME/sessions/**/rollout-*.jsonl` 中持续写入事件。每个 turn 有明确的：

- `event_msg / task_started`：一轮任务开始；
- `event_msg / task_complete`：一轮任务结束，带最后回答、耗时、turn ID。

服务器上已经实现 `codex-status` 只读 watcher：

- 读取共享 rollout；
- 识别 `working / idle / closed / stale`；
- 提取最后一次用户问题（`last_user_message`）和最后一次 Codex 回答（`last_agent_message`）；
- 写共享状态 JSON；
- 通过 ntfy 把事件以 **JSON** 推送到手机。

服务器端**不调用任何模型 API，不需要 AI API key**。手机端也不需要 VPN：服务器主动出站到 ntfy，手机订阅 ntfy topic 即可。

---

## 2. 目标

安卓 App 需要实现：

1. 订阅 ntfy topic，接收服务器推送的 JSON 事件；
2. 当 `event = task_complete` 时：
   - 发高优先级通知；
   - 震动/响铃；
   - 展示 session 标题、最后一次 Q、最后一次 A、耗时；
   - 提供“复制继续命令”按钮（`codex-open <session-id>`）；
3. 当 `event = task_started` 时（可选）：
   - 低优先级通知/常驻状态；
   - 展示当前正在执行的 prompt；
4. 对 `event = test` 做测试通知；
5. 用 `event_id` 去重，避免同一条事件重复提醒；
6. 本地保存最近事件，App 启动时能显示最近状态；
7. 不尝试直接向 Codex 发送 prompt；用户收到通知后回到服务器终端自行下发下一步。

---

## 3. 系统架构

```text
服务器容器 / 共享盘
  CODEX_HOME/sessions/**/rollout-*.jsonl
            │ 只读 tail
            ▼
  codex-status watcher
    ├── 写 codex-status.json（完整状态，供公司电脑）
    └── task_started / task_complete
            │ JSON event
            ▼
        ntfy.sh
            │ HTTPS / WebSocket
            ▼
  安卓 App（无需 VPN）
```

- 服务器不需要开放任何入站端口；
- 手机不连接公司 VPN，也不直接连接服务器；
- 公司电脑如需要完整状态，可通过 VPN/SSH 读取状态 JSON；
- 所有消息都是服务器主动出站。

---

## 4. 服务器端已实现的部分

### 4.1 目录

```text
/mnt/share/z00937950/tools/codex-status/
├── bin/codex-status                 # 主程序（755）
├── config.json                      # 配置（600）
├── state/codex-status.json          # 完整状态快照（644，每 1.5s 更新）
├── state/codex-status.json.lock     # 单 watcher 锁
├── README.md                        # 运维说明
├── schema.json                      # 完整状态 JSON Schema（codex-status-v1）
├── event-schema.json                # 手机事件 JSON Schema（codex-status-event-v1）
└── example-status.json              # 完整状态示例

/mnt/share/z00937950/tools/bin/codex-status
    -> ../codex-status/bin/codex-status   # PATH 兼容软链
```

`.bashrc` 快捷命令：

```bash
cs    # 等价于 /mnt/share/z00937950/tools/codex-status/bin/codex-status
```

### 4.2 启动/停止

```bash
source /mnt/share/z00937950/tools/env.sh

cs                 # 前台 dashboard，Ctrl+C 停止（同时停止推送）
cs --once          # 只打印一次
cs --test-push     # 给手机发一条 JSON 测试事件
cs --history 01a161fb-8dba-7ae3-a260-abdee005da7a --tail 20
```

同一时间只允许一个 watcher（共享锁会拒绝第二个）。

### 4.3 配置

```text
/mnt/share/z00937950/tools/codex-status/config.json   (600)
```

关键字段：

| 字段 | 含义 |
|---|---|
| `ntfy_url` | 固定 `https://ntfy.sh` |
| `ntfy_topic` | 手机订阅的 topic（**secret**，向用户索取，不要硬编码进公开仓库） |
| `notify_start` | 是否推送 `task_started`（当前 `true`；设 `false` 可把 ntfy 消息量减半） |
| `notify_complete` | 是否推送 `task_complete`（默认 `true`） |
| `truncate` | 推送摘要中 A 的最大字符数（默认 220） |
| `event_chars` | JSON 事件 `session` 中 Q/A 的最大字符数（默认 200） |
| `max_event_bytes` | 单条事件 JSON 的 UTF-8 上限（默认 3500，ntfy 单条消息上限约 4096 字节）；设为 `0` 关闭限制并自动使用 `store_chars` 长度 |
| `store_chars` | 状态文件 `codex-status.json` 中 Q/A 的最大字符数（默认 4000，不影响推送大小） |
| `watch_hours` | 扫描最近多少小时的 rollout（默认 72） |
| `max_sessions` | dashboard/状态里保留的顶层 session 数（默认 6） |
| `poll_seconds` | 轮询间隔（默认 1.5 秒） |
| `stale_seconds` | working 超过多久无事件且无锁，标记 stale（默认 1800 秒） |

---

## 5. 手机如何接收

### 5.1 最简单：ntfy App

1. 安装 **ntfy** App（Android / iOS）；
2. 添加订阅：
   - Server：`https://ntfy.sh`
   - Topic：`<NTFY_TOPIC>`（由用户提供）
3. 不需要账号、不需要 VPN；
4. 服务器执行 `cs --test-push` 后，手机应收到一条 `[Codex] test`。

### 5.2 自己写 App 时读取 ntfy

ntfy 的每条消息外层是 ntfy envelope，`message` 字段才是我们的事件 JSON 字符串。

HTTP 拉取：

```text
GET https://ntfy.sh/<NTFY_TOPIC>/json?poll=1&since=all
```

WebSocket 实时订阅：

```text
wss://ntfy.sh/<NTFY_TOPIC>/ws
```

ntfy envelope 示例：

```json
{
  "id": "Bvkx1ow1Jcke",
  "time": 1793549034,
  "event": "message",
  "topic": "<NTFY_TOPIC>",
  "title": "[Codex] 01a161fb 完成",
  "message": "{\"schema\":\"codex-status-event-v1\", ...}"
}
```

**App 必须解析 `message` 字段的 JSON**，而不是把整个 envelope 当事件。

---

## 6. 正式事件协议：`codex-status-event-v1`

Schema 文件：

```text
/mnt/share/z00937950/tools/codex-status/event-schema.json
```

### 6.1 顶层字段

| 字段 | 类型 | 必填 | 含义 | 示例 |
|---|---|---|---|---|
| `schema` | string | 是 | 协议版本，固定 `codex-status-event-v1` | `codex-status-event-v1` |
| `event_id` | string | 是 | 事件唯一 ID，用于去重 | `2f9f9db58cedaa95` |
| `event` | string | 是 | `task_started` / `task_complete` / `test` | `task_complete` |
| `sent_at` | string | 是 | 服务器发送时间，ISO-8601 带时区 | `2026-11-02T00:05:40+08:00` |
| `severity` | string | 是 | 建议优先级：`low` / `normal` / `high` | `high` |
| `summary` | string | 是 | 可直接展示的多行摘要（标题、Q、A、耗时） | 见示例 |
| `source` | object | 是 | 事件来源 | 见下表 |
| `session` | object/null | 是 | 会话快照；`event=test` 时为 `null` | 见下表 |
| `action` | object | 是 | App 建议动作 | 见下表 |

### 6.2 `source`

| 字段 | 类型 | 含义 | 示例 |
|---|---|---|---|
| `watcher_host` | string | 运行 watcher 的机器 | `node-39-101` |
| `codex_home` | string | 共享 CODEX_HOME | `/mnt/share/z00937950/tools/codex-cli/home` |
| `rollout` | string/null | rollout 文件路径；test 为 null | `/mnt/share/.../rollout-....jsonl` |

### 6.3 `session`

| 字段 | 类型 | 含义 | 示例 |
|---|---|---|---|
| `session_id` | string | Codex session UUID | `01a161fb-8dba-7ae3-a260-abdee005da7a` |
| `title` | string | 会话标题（首条用户消息摘要） | `MRV2 Draft Sliding Window ...` |
| `cwd` | string | 工作目录 | `/mnt/share/z00937950` |
| `state` | string | `working` / `idle` / `closed` / `stale` / `unknown` | `idle` |
| `writer_lock` | string | TUI 是否还占着 writer lock | `held` |
| `turn_id` | string | 本轮 turn ID | `01a196a6-...` |
| `started_at` | string/null | 本轮开始时间 | `2026-11-01T18:27:05+08:00` |
| `completed_at` | string/null | 本轮完成时间 | `2026-11-02T00:05:40+08:00` |
| `duration_ms` | integer/null | 本轮耗时（毫秒） | `2000` |
| `duration_human` | string/null | 人类可读耗时 | `2s` / `39m44s` / `1h02m03s` |
| `last_user_message` | string | 最后一次用户 prompt（可能截断） | `第五个问题：回答 DONE5` |
| `last_agent_message` | string | 最后一次 Codex 回答（可能截断） | `DONE5` |

### 6.4 `action`

| 字段 | 类型 | 含义 | 示例 |
|---|---|---|---|
| `type` | string | `task_started` / `task_complete` / `test` | `task_complete` |
| `requires_human` | boolean | 是否需要用户处理 | `true` |
| `hint` | string | 给用户的提示 | `回到服务器容器，运行建议命令下发下一步` |
| `suggested_command` | string | 可选；建议在服务器执行的命令 | `codex-open 01a161fb-...` |

### 6.5 示例：`task_complete`

```json
{
  "schema": "codex-status-event-v1",
  "event_id": "2f9f9db58cedaa95",
  "event": "task_complete",
  "sent_at": "2026-11-02T00:05:40+08:00",
  "severity": "high",
  "summary": "[Codex] 11111111 完成 (2s)\n测试问题：请回答 OK\nQ: 第五个问题：回答 DONE5\nA: DONE5",
  "source": {
    "watcher_host": "node-39-101",
    "codex_home": "/mnt/share/z00937950/tools/codex-cli/home",
    "rollout": "/mnt/share/z00937950/tools/codex-cli/home/sessions/2026/11/01/rollout-11111111-1111-1111-1111-111111111111.jsonl"
  },
  "session": {
    "session_id": "11111111-1111-1111-1111-111111111111",
    "title": "测试问题：请回答 OK",
    "cwd": "/mnt/share/z00937950",
    "state": "idle",
    "writer_lock": "held",
    "turn_id": "turn-5",
    "started_at": "2026-11-02T00:05:38+08:00",
    "completed_at": "2026-11-02T00:05:40+08:00",
    "duration_ms": 2000,
    "duration_human": "2s",
    "last_user_message": "第五个问题：回答 DONE5",
    "last_agent_message": "DONE5"
  },
  "action": {
    "type": "task_complete",
    "requires_human": true,
    "hint": "回到服务器容器，运行建议命令下发下一步",
    "suggested_command": "codex-open 11111111-1111-1111-1111-111111111111"
  }
}
```

### 6.6 示例：`task_started`

```json
{
  "schema": "codex-status-event-v1",
  "event_id": "a1b2c3d4e5f60708",
  "event": "task_started",
  "sent_at": "2026-11-02T00:10:00+08:00",
  "severity": "low",
  "summary": "[Codex] 01a161fb 开始\nMRV2 Draft Sliding Window ...\nQ: 继续执行当前阶段 ...",
  "source": {
    "watcher_host": "node-39-101",
    "codex_home": "/mnt/share/z00937950/tools/codex-cli/home",
    "rollout": "/mnt/share/.../rollout-....jsonl"
  },
  "session": {
    "session_id": "01a161fb-8dba-7ae3-a260-abdee005da7a",
    "title": "MRV2 Draft Sliding Window ...",
    "cwd": "/mnt/share/z00937950",
    "state": "working",
    "writer_lock": "held",
    "turn_id": "01a196a6-...",
    "started_at": "2026-11-02T00:10:00+08:00",
    "completed_at": null,
    "duration_ms": null,
    "duration_human": null,
    "last_user_message": "继续执行当前阶段 ...",
    "last_agent_message": ""
  },
  "action": {
    "type": "task_started",
    "requires_human": false,
    "hint": "任务正在执行，无需操作"
  }
}
```

### 6.7 示例：`test`

```json
{
  "schema": "codex-status-event-v1",
  "event_id": "test-40caae82d530",
  "event": "test",
  "sent_at": "2026-11-02T00:05:01+08:00",
  "severity": "low",
  "summary": "[Codex] test\ncodex-status 推送测试",
  "source": {
    "watcher_host": "node-39-101",
    "codex_home": "/mnt/share/z00937950/tools/codex-cli/home",
    "rollout": null
  },
  "session": null,
  "action": {
    "type": "test",
    "requires_human": false,
    "hint": "测试消息"
  }
}
```

---

## 7. 完整状态快照：`codex-status-v1`（公司电脑用）

手机只接收事件；如果公司电脑需要“当前所有 session 的状态”，读：

```text
/mnt/share/z00937950/tools/codex-status/state/codex-status.json
```

Schema：

```text
/mnt/share/z00937950/tools/codex-status/schema.json
```

公司电脑通过 VPN/SSH：

```bash
ssh <user>@80.5.25.101 \
  'cat /mnt/share/z00937950/tools/codex-status/state/codex-status.json'
```

顶层字段：

| 字段 | 含义 |
|---|---|
| `schema` | `codex-status-v1` |
| `generated_at` | 状态生成时间 |
| `watcher_host` | watcher 所在机器 |
| `watch_count` | 当前跟踪的 session 数 |
| `push` | 最近一次推送状态 |
| `ntfy` | ntfy 地址/topic（如果启用） |
| `sessions[]` | 每个 session 的状态、Q/A、耗时、锁 |
| `last_events[]` | 最近事件 |

`sessions[]` 的字段与事件里的 `session` 基本一致，另有 `elapsed_seconds`、`last_event_at`、`rollout`、`mtime`。

---

## 8. App 行为建议

### 8.1 通知与震动

| 事件 | 通知优先级 | 建议震动 | 说明 |
|---|---|---|---|
| `task_complete` | 高 | `[0, 300, 150, 300]`（两段） | 需要用户处理；带 Q/A/耗时 |
| `task_started` | 低/静默 | `[0, 100]` 或不震动 | 仅表示任务开始 |
| `test` | 默认 | `[0, 200]` | 测试通道 |

- Android 8+ 需要 NotificationChannel；
- `task_complete` 建议使用高重要性 channel，允许声音/震动；
- 尊重用户的勿扰/静音设置；
- 可在 App 设置里提供“震动模式/静音时段”。

### 8.2 去重与顺序

- 用 `event_id` 去重；保存最近 100–500 个 `event_id`；
- ntfy 可能重复投递/乱序；按 `sent_at` 排序；
- 同一 `turn_id` 的 `task_started` 和 `task_complete` 可以关联；
- 如果收到未知 `schema`，展示 `summary`，不要崩溃。

### 8.3 通知内容

建议通知：

```text
[Codex] 01a161fb 完成 (39m44s)
MRV2 Draft Sliding Window ...
Q: 补充当前精简任务 ...
A: Full8独立数值检查已越过之前失败的身份检查 ...
```

- 点击通知打开 App 详情页；
- 详情页显示 `summary`、session 字段、`suggested_command`；
- 提供“复制继续命令”按钮，复制：

```text
codex-open <session_id>
```

- App 不直接执行 SSH/命令；用户复制后到服务器终端执行。

### 8.4 后台运行

- 使用 ntfy 的 WebSocket/HTTP；建议前台服务（Foreground Service）保持连接；
- Android Doze 可能断连；重连后可用 `since=` 拉取漏掉的消息；
- 监听开机广播，恢复订阅（可选）；
- 不要过度唤醒；`task_started` 可静默。

### 8.5 设置项

- ntfy server（默认 `https://ntfy.sh`）
- ntfy topic（必填，secret）
- 是否接收 `task_started`
- 震动模式/声音/静音时段
- 只显示最近 N 条事件
- 是否保存 Q/A 全文（隐私）

### 8.6 隐私

- ntfy topic 是访问凭据；不要硬编码进公开仓库或截图；
- 消息正文可能包含代码/路径；生产环境建议自建 ntfy 或带认证的 ntfy；
- App 本地存储建议加密（EncryptedSharedPreferences / SQLCipher）；
- 不要在通知中显示过长/敏感内容；可用 `truncate` 控制服务器侧长度。

---

## 9. 公司电脑替代路径

如果手机端暂时不想用 ntfy：

- 公司电脑轮询状态 JSON（见第 7 节）；
- 公司电脑 App/agent 发现某个 session 从 `working` 变为 `idle/closed`，用 Welink CLI 给你发消息；
- 公司电脑也可以把状态 JSON 转发到 ntfy，供手机使用。

服务器端不需要保存 Welink 凭据。

---

## 10. 测试与验收

### 10.1 测试命令

在服务器容器：

```bash
source /mnt/share/z00937950/tools/env.sh

# 1) 通道测试
cs --test-push

# 2) 合成 task_started（测试低优先级/working 展示）
cs --test-event task_started

# 3) 合成 task_complete（测试高优先级、震动、Q/A、action）
cs --test-event task_complete
```

预期：

| 命令 | event | severity | session.state | 说明 |
|---|---|---|---|---|
| `--test-push` | `test` | low | null | 只验证通道 |
| `--test-event task_started` | `task_started` | low | working | 测试“开始”通知 |
| `--test-event task_complete` | `task_complete` | high | closed | 测试“完成”通知、Q/A、action |

合成事件使用 `session_id=00000000-0000-0000-0000-000000000001`，只用于 App 测试，不对应真实 Codex 会话。

真实任务：

```bash
cs
```

在另一个终端向某个 Codex TUI 发送一条短 prompt；当该 turn 完成时：

- `cs` 显示 `task_complete`；
- 手机收到 `task_complete` JSON；
- 通知显示 Q/A/耗时；
- 点击/复制 `codex-open <session-id>`。

### 10.2 验收标准

- [ ] 手机不连公司 VPN 能收到 `test` 事件；
- [ ] `task_complete` 事件 `severity=high`，包含正确的 Q/A/耗时；
- [ ] 同一 `event_id` 不会重复通知；
- [ ] 通知带震动/声音（按用户设置）；
- [ ] App 能显示最近事件和历史状态；
- [ ] 公司电脑能通过 SSH 读取 `codex-status.json`；
- [ ] 服务器无需 AI API key，无需开放入站端口；
- [ ] App 不会尝试直接向 Codex 发送 prompt。

---

## 11. 参数速查

| 参数 | 含义 |
|---|---|
| `event` | 事件类型：`task_started` / `task_complete` / `test` |
| `severity` | 建议优先级：`low` / `normal` / `high` |
| `event_id` | 去重 ID |
| `summary` | 可直接展示的摘要 |
| `session.state` | `working` / `idle` / `closed` / `stale` / `unknown` |
| `session.writer_lock` | `held` = TUI 还开着；`free` = 已退出 |
| `session.duration_human` | 人类可读耗时 |
| `session.last_user_message` | 最后一次用户问题 |
| `session.last_agent_message` | 最后一次 Codex 回答 |
| `action.requires_human` | 是否需要用户处理 |
| `action.suggested_command` | 建议在服务器执行的命令 |

---

## 12. 后续扩展

- Claude Code 会话（JSONL 格式不同，需要单独解析）；
- 周期性完整状态推送（把 `codex-status-v1` 定期发到 ntfy）；
- App 内直接触发 `codex-open`（需要额外的控制协议，当前不做）；
- 公司电脑 HTTP 中转/多用户鉴权；
- 自建 ntfy 或带认证的 ntfy。

---

*本规格与服务器实现同步：`/mnt/share/z00937950/tools/codex-status/`。*
