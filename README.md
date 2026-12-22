# Dev Handoff · 开发交接

**换一个 AI，也能接着原来的进度做项目。**

Dev Handoff 是一个轻量级的 Agent Skill，面向使用 Codex、其他编程助手或 Vibe Coding 工作流的开发者，尤其适合经常暂停开发、切换工具、或受到使用额度限制的人。

[查看完整 Skill（SKILL.md）](SKILL.md) · [快速开始](#快速开始) · [使用示例](#使用示例)

## 为什么做这个 Skill？

AI 编程时，最让人头疼的往往不是代码本身，而是开发中途不得不停下来。下次接手的 AI 可能不知道上一轮改过什么、哪些功能实际上可用、哪些还没测试，甚至重复或覆盖已有修改。

Dev Handoff 将这些问题转化为一套固定但简洁的交接方式，尽可能保留可核对的事实。

## 它能做什么？

- **进度存档**：保存当前开发状态、关键文件、Git 基准、测试结果及下一步。
- **暂停交接**：额度紧张时，先保存必要信息，而不是继续开启新任务。
- **非编码接力**：另一位 AI 可以基于摘要整理需求、设计、技术方案和验收用例。
- **恢复开发**：原来的开发 Agent 再次读取交接，核对真实工作区后继续，不盲目覆盖改动。

```mermaid
flowchart LR
    A["AI 开发"] --> B["存档 / 暂停"]
    B --> C["交接摘要"]
    C --> D["另一 AI 准备需求和方案"]
    D --> E["恢复开发前核对"]
    E --> A
```

## 快速开始

### 方法一：作为 Codex 项目 Skill

1. 下载本仓库，或打开 [SKILL.md](SKILL.md) 保存文件。
2. 在自己的开发项目根目录放置如下文件：

```text
your-project/
└── .agents/
    └── skills/
        └── dev-handoff/
            └── SKILL.md
```

3. 在 Codex 中选择该 Skill；也可以明确发送：

```text
使用 $dev-handoff，为当前项目生成开发交接。
```

若当前客户端的 Skill 列表未显示，重新打开会话或直接让 Agent 读取上述 SKILL.md。参考 [Codex Skills 官方文档](https://developers.openai.com/codex/skills)。

### 方法二：不安装，直接使用

将 [SKILL.md](SKILL.md) 发给其他能够读取 Markdown 指令的 AI，并附上项目最新的交接摘要，告诉它你希望进入哪个模式。无需额外脚本或 API 密钥；是否能访问和修改代码取决于实际工具权限。

## 使用示例

假设正在开发健身记录功能，暂时没有足够额度继续。

| 场景 | 可以直接发送的指令 |
| --- | --- |
| 小阶段完成 | 使用 dev-handoff，给当前进度做一次存档。 |
| 即将暂停 | 使用 dev-handoff，停止开发并生成交接摘要。 |
| 交给另一个 AI | 根据这份交接做非编码准备，先整理需求和测试方案，不修改代码。 |
| 继续开发 | 使用 dev-handoff，核对当前文件和交接状态，再恢复开发。 |

Skill 生成的摘要会包含：

```text
项目：健身记录应用（示例）
代码基准：main / 当前提交号 / 未提交改动
本轮完成：新增训练记录表单
实际验证：表单提交通过；重开后读回尚未验证
尚未完成：历史记录持久化
下一步：保存一条测试记录，重新打开后仍能查看
其他 AI 可做：设计异常输入和重复提交的验收用例
```

以上为示例，不代表真实项目测试结果。

## 关于额度、同步和安全

- 本 Skill 不改变 Codex、ChatGPT 或其他 AI 的计费和额度规则，不会自动获知剩余额度。
- 它不会自动共享本地代码、同步 Git 或接管其他设备。需要另一个 Agent 改代码时，要先确认它能够访问正确的版本。
- 已有的 AGENTS.md、PRD、Spec 和工程日志仍是项目依据，交接摘要仅补充最新状态。
- 不应将 API Key、密码、隐私数据或未经允许的项目内容放入可分享的交接摘要。
- 如果额度极低，先进行简短存档；不要把全部交接操作留到额度耗尽之后。

## 文件结构

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | Agent 实际读取的交接指令 |
| README.md | 项目简介、使用说明与示例 |

本仓库只包含独立 Skill 及说明，不包含任何具体应用的源代码。

---

**English summary**

Dev Handoff is a lightweight, instruction-only Agent Skill for checkpointing work, pausing development, preparing the next task with another assistant, and safely resuming. It preserves verifiable progress and testing status while respecting existing project files and tool access. It does not bypass usage limits or automatically synchronize repositories.

