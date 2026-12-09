<div align="center">

# DSH Novel & Tavern Studio

**English** · [中文快速上手教程](TUTORIAL.quick.zh.md) · [中文完整文档](TUTORIAL.zh.md)

*A decoupled **Long-Form Novel Writing Studio (24 AI Tools)** & **SillyTavern-Compatible Roleplay Tavern Extension** built on [DeepSeek Harness (`dsh`)](https://github.com/deepseek-ai/dsh).*

</div>

---

## What This Extension Adds

Built atop the plugin-based [DeepSeek Harness](https://github.com/deepseek-ai/dsh) architecture (powered by Cordis), **DSH Novel & Tavern Studio** introduces two decoupled, production-ready plugin packages (`@deepseek-ai/dsh-novel-bundle` + `@deepseek-ai/dsh-client-ui-novel`):

### 1. Novel Writing Studio (🖋 Novel Mode)
- **24 Dedicated AI Writing Tools**: End-to-end agent toolset for creating/querying characters, world state, timeline events, foreshadowing threads, creative decisions, chapter knowledge, and manuscript drafts.
- **Live Synchronized Workspace Panel**: Inspect world state, story timeline, active foreshadowing, creative logs, and chapter manuscripts in real time alongside Agent execution.

### 2. SillyTavern-Compatible Tavern (🍺 Tavern Mode)
- **Native Character Card & Lorebook Import**: Parses SillyTavern **PNG character cards** (embedded metadata chunks) and **JSON cards**, automatically extracting bundled World Info / Lorebooks into an editable library.
- **WeChat-Style Chat UI & Rich Card Renderer**: Supports multi-greeting switching, greeting persistence into chat history, **MVU variable state tracking**, `promptOnly` script execution, and interactive HTML/card rendering.
- **Clean Decoupling**: Tavern mode operates independently even when the Novel Studio service is unmounted.

---

## Architecture

| Package / Layer | Responsibility |
| --- | --- |
| `@deepseek-ai/dsh-novel-bundle` | Host-side Novel Studio service, 24 Agent tools, Tavern character/lorebook store & PNG/JSON parser |
| `@deepseek-ai/dsh-client-ui-novel` | Browser client plugin providing the floating Novel & Tavern panels, WeChat-style chat UI, and card renderer |
| DeepSeek Harness Core (Upstream) | Cordis plugin runtime, LLM provider adapters, session management & Web UI shell |

---

## Quick Start

```sh
git clone https://github.com/makenwjz/dsh-novel-tavern.git
cd dsh-novel-tavern
pnpm install
pnpm run build:lib:host
pnpm run build:lib:client

# Launch Web UI
node apps/cli/lib/bin.js web --port 3080
```

Open `http://127.0.0.1:3080` to access both the **🖋 Novel Studio** and **🍺 Tavern** floating panels in the bottom-right corner. For detailed Chinese walkthroughs, see [TUTORIAL.quick.zh.md](TUTORIAL.quick.zh.md) and [TUTORIAL.zh.md](TUTORIAL.zh.md).

---

## Upstream Attribution & License

- Built as a community extension on top of **[DeepSeek Harness (`deepseek-ai/dsh`)](https://github.com/deepseek-ai/dsh)**; not affiliated with DeepSeek AI.
- Licensed under the repository [LICENSE](LICENSE); third-party notices are preserved in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
