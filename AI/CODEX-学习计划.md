# Codex 学习手册

这份手册分三步。先搞懂每个概念，并在当前 Codex 里亲手体验一次。再看一个公开、权威、把这些文件真正放进 Git 的仓库。最后给你一个你自己做的题目。我不替你做这个题目。

## 第一步：理念，以及你怎么体验

Codex 是一个会读仓库、改文件、跑命令的编码代理。它不是一个功能开关。你要分清「谁在做」「默认允许什么」「重复流程怎么记」「并行时文件会不会撞车」。

### Agent 是干什么的

Agent 就是一次有目标的 Codex 会话。它能看代码、改代码、跑测试，然后把结果交回来。

主 Agent 是你正在说话的这个任务。它负责听你的要求、做决定、交付最终结果。

子 Agent 是主 Agent 派出去的帮手。官方行为是：你不明确说「使用子代理」或「并行派几个代理」，它不应该自己分裂。子代理适合同时做互不依赖的事，例如一个只读查代码，一个跑测试。它们更费 token，所以只在任务真的能拆开时用。

体验。新开一个任务，或就在能读这个仓库的任务里发：

```text
不要使用子代理。只用你自己，用三句话说明：主 Agent 和子 Agent 的差别。不要改文件。
```

然后再发一次：

```text
使用两个子代理，并行，只读，不要改文件。
代理 A：只回答「子代理适合做什么」。
代理 B：只回答「子代理不适合做什么」。
你等两边都回来，再各用一句话汇总。
```

你要看到的差别：第一句它自己答完。第二句它才会提到派出去的代理和两边的摘要。

### config.toml 是干什么的

`config.toml` 是开关和默认值，不是项目说明书。它决定默认模型、沙箱、什么时候问你、Windows 沙箱、是否允许联网。

两个位置：

- `~/.codex/config.toml`：只对你这台电脑。模型偏好、私人路径放这里。
- 仓库 `.codex/config.toml`：给这个项目。只有你信任该项目后才会加载。登录地址、供应商、profile 不要写在项目配置里，官方会忽略它们。

沙箱是「能不能做」：`read-only` 只看，`workspace-write` 能改当前工作区，`danger-full-access` 拆掉边界。审批是「要不要问你」：`on-request` 表示沙箱内可做，越界才问。学习阶段用 `workspace-write` 加 `on-request`。

体验。不要改你的真配置。把下面这段发给 Codex：

```text
不要改任何文件。假设计我要给当前仓库加一份 .codex/config.toml。
用我能直接保存的 TOML 写出最小配置：workspace-write、on-request、Windows elevated、默认不联网。
然后用四行说明：哪一行是沙箱，哪一行是审批，哪一行只在 Windows 有意义，为什么不把模型供应商写进项目配置。
```

你要看到的结果：它给出一份短 TOML，并且说清项目配置管默认行为，不管账号和供应商。

### Skill 是干什么的

Skill 是一份可重复的工作说明，外加可选脚本。目录里必须有 `SKILL.md`，开头写 `name` 和 `description`。Codex 一开始只看名字和描述，真用到时才读正文。所以描述要写清「什么时候用」。

- 只给你自己：`$HOME/.agents/skills`
- 给这个仓库的人：仓库根目录 `.agents/skills`

它不是强制拦截。它是「下次遇到同类任务，按这个流程做」。强制拦截用 Hook。

体验：

```text
不要创建文件。为一个叫 run-tests 的 Skill 写出 SKILL.md 全文。
触发条件：我明确说「按仓库约定跑测试」。
流程只有三步：先找 AGENTS.md 里的测试命令，再运行，最后贴出命令和退出码。
找不到命令就停下来问我，不要猜。
```

你要看到的结果：一份带 frontmatter 的短说明。你先读懂，再决定要不要自己存成 `.agents/skills/run-tests/SKILL.md`。

### Git worktree 是干什么的

Worktree 是同一份 Git 历史的另一个工作目录。两个任务可以同时改，文件不会互相覆盖。没有 Git 仓库，就没有 worktree。

在 Codex 应用里，新建任务时选 Worktree，不要选 Local。Local 直接改你眼前的目录。做完可以用 Handoff 把任务搬回去。自动化任务在 Git 仓库里也会落在独立后台 worktree。

体验。先在你的练习仓库自己执行，不要让 Codex 替你建：

```powershell
git status
git worktree list
```

如果 `git status` 能跑，再发：

```text
不要创建 worktree，不要改文件。根据我贴上来的 git status 和 git worktree list，告诉我：如果我要同时试两个改法，应该新建 Local 还是 Worktree，以及做完后用哪条命令确认改动不在当前目录。
```

你要看到的结果：它建议 Worktree，并让你用 `git status` 与 `git worktree list` 核对改动位置。

### 子代理和 worktree 怎么配合

子代理解决「谁同时干活」。Worktree 解决「文件放在哪，会不会撞车」。两个互不依赖的改动，应该是两个 worktree，而不是两个子代理写同一个目录。

一个功能内部又查又改，可以在同一个 worktree 里派子代理：一个只读，一个修改。修改代理的写入范围要写死。

体验：

```text
不要执行。我有两个独立实验：A 改测试，B 改文档。
用六行说明：要几个 worktree，要不要子代理，主 Agent 负责什么，怎样避免两个实验改到同一个文件。
```

你要看到的结果：两个 worktree；每个里面最多一个写文件的代理；主 Agent 只负责派工和汇总。

## 第二步：看一个权威公开仓库

公开资料里，Cisco、Ramp 这些大厂案例没有把内部产品仓库和 `.codex` 配置公开。能在 GitHub 上逐文件核对的权威例子是 Trail of Bits 的配置仓库：

https://github.com/trailofbits/codex-config

这不是他们用 Codex 做出来的业务产品。这是一家安全公司公开的 Codex 操作手册，里面同时有 `AGENTS.md`、`config.toml`、hooks、rules、skills。用它学习「这些文件各自干什么」比看一个只有 README 的玩具仓库更可靠。

官方产品源码是 https://github.com/openai/codex 。那里有 Codex 自己怎么读 `AGENTS.md`，以及官方示例 Skill。Skill 目录的现行例子以 OpenAI 插件仓库为准；旧的 `openai/skills` 已标明废弃。

你自己克隆后只读，不要安装进 `~/.codex`：

```powershell
git clone --depth 1 https://github.com/trailofbits/codex-config.git
```

然后在那个目录新开一个只读 Codex 任务，发：

```text
只读。不要安装，不要复制到我的用户目录，不要改文件。
对照 README、AGENTS.md、global-agents.md、config.toml、hooks、rules、.agents/skills。
用表格告诉我：每个路径是给使用者的，还是给这个配置仓库的贡献者的。
再指出：哪一份 AGENTS.md 不能当成全局模板。
```

读的时候按这个对照，不要混：

| 他们仓库里的文件 | 作用 | 你不该误会成什么 |
| --- | --- | --- |
| 根目录 `AGENTS.md` | 给改这个配置仓库的人看 | 不是装进你电脑的全局规则 |
| `global-agents.md` | 安装后才会变成 `~/.codex/AGENTS.md` | 不是项目业务说明 |
| `config.toml` | 默认沙箱、权限、模型等机器可读默认值 | 不是操作步骤 |
| `hooks/` | 生命周期里真执行的检查，例如拦截危险命令 | 不是写给模型看的建议 |
| `rules/default.rules` | 命令在沙箱外时允许、询问还是禁止 | 不能代替沙箱 |
| `.agents/skills/` | 可重复流程，例如安装这套配置 | 不是强制门禁 |

他们自己的仓库说明写得很明确：能编码成默认行为的，就放进 `config.toml`、hook、rule 或 skill，不要只留在 README 里。这就是你要学的分层。


### 最新、最火：学他们怎么写 Skill

2026 年 10 月公开快照里，最火、而且 Codex 应用和 CLI 都能从官方插件市场安装的是：

https://github.com/obra/superpowers

约 30 万 star，2026-10 仍在更新。作者是 Jesse Vincent。它是一套给编码代理用的工作方法，不是某个大厂用 Codex 做出来的业务 App。公开仓库里没有「大厂产品 + 完整 `.codex`」这种组合。不要把这两个仓库说成同一件事。

对照：

| 仓库 | 你学什么 | 不要误会成什么 |
| --- | --- | --- |
| `trailofbits/codex-config` | `config.toml`、hooks、rules、权限、两份 `AGENTS.md` | 不是业务产品 |
| `obra/superpowers` | `SKILL.md` 怎么写触发条件、流程、子代理和 worktree | 不是沙箱和权限模板 |
| `openai/codex` | Codex 自己怎么读 `AGENTS.md` | 不是「用 Codex 完成的应用」 |

Superpowers 的核心文件是每个技能目录里的 `SKILL.md`。开头的 `description` 决定 Codex 什么时候该用它；正文才是步骤。先读这几个，不要一次读完：

- `skills/brainstorming/SKILL.md`：先把需求和设计问清楚，再写代码。
- `skills/writing-plans/SKILL.md`：把设计拆成可执行计划。
- `skills/test-driven-development/SKILL.md`：先写失败测试，再写实现。
- `skills/using-git-worktrees/SKILL.md`：改代码前先隔离目录。
- `skills/subagent-driven-development/SKILL.md`：计划里的独立任务才派子代理。
- `skills/requesting-code-review/SKILL.md`：做完先审查。
- `skills/verification-before-completion/SKILL.md`：没跑验证就不能说做完。

他们的写法可以记成四条：一个技能只做一件事；描述写触发条件，不写空话；步骤要可执行；子代理和 worktree 写在流程里，不写进 `config.toml`。

只读克隆，不要安装进 `~/.codex`，也不要在插件市场点安装：

```powershell
git clone --depth 1 https://github.com/obra/superpowers.git
```

在那个目录新开只读任务，发：

```text
只读。不要安装插件，不要复制到我的用户目录，不要改文件。
打开 skills/using-git-worktrees/SKILL.md 和 skills/subagent-driven-development/SKILL.md。
用中文回答四个问题：
1. 每个技能的 description 在什么情况下才会被用到？
2. 他们把 worktree 和子代理写成了步骤，还是写成了 config.toml？
3. 哪几步是主 Agent 必须自己做的，哪几步才允许派子代理？
4. 如果我把这两份技能装进全局，会不会改变沙箱和审批？为什么？
```

你要看到的结果：触发靠描述；隔离靠 worktree；并行靠你明确要求的子代理；这两份技能不代替 `config.toml` 的沙箱。

看懂一份之后，把那份 `SKILL.md` 贴回来。我只帮你拆它的写法，不替你安装。
## 第三步：你自己的题目

题目：给一个你已经有的小仓库加一层 Codex 操作约定。不要新造业务系统。

完成时仓库里只应多出这些你手写或让 Codex 起草、但由你保存的文件：

- `AGENTS.md`：这个仓库是什么、测试命令、不能动的目录、怎样算做完。
- `.codex/config.toml`：`workspace-write`、`on-request`、默认不联网。先不要写密钥和供应商。
- `.agents/skills/run-tests/SKILL.md`：只描述「按仓库约定跑测试」。
- 一份你自己写的 `LEARNING.md`：记录你体验主 Agent、子代理、worktree 时各自看到了什么。

不要在这个题目里做插件，不要做企业 `requirements.toml`，不要开 `danger-full-access`。

验收只有四条：

1. 新开任务后，它能按 `AGENTS.md` 找到测试命令。
2. 你拒绝一次联网安装，它停住，而不是改成 full access。
3. 你明确要求两个只读子代理时，主任务只汇总两边摘要。
4. 你在另一个 worktree 里改文件时，原目录 `git status` 仍干净。

做完把 `AGENTS.md` 草稿贴回来。我只帮你看分层有没有放错，不替你写项目。

