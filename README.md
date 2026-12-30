![MemoryRouter](assets/icon.png)

# MemoryRouter

**One memory for every AI.**

Switch AIs without starting over. MemoryRouter gives ChatGPT, Claude, Muse, Grok Bot and every other AI one memory that belongs to you. Connect the AIs you use and take your story with you.

Tell ChatGPT, "Remember that Dad wants one night on a sleeper train in Italy." Later, open Claude and ask, "What was the one thing Dad wanted to do on our trip?" The sleeper train. You never had to tell Claude.

Your writing voice can travel the same way. So can the decision you made in Muse or the project brief you want Grok Bot to build from. Pick the AI for what you want to do next, not for what you've already told it.

Install MemoryRouter and connect your first two AIs.

What's the first thing you want them both to remember?

## Try asking

- Show me the writing preferences I can take to ChatGPT.
- Save my trip plans so I can pick them up in Muse.
- Send the product details to Mary's AI so she can build the brief.

## What you can do

- Carry your preferences and memories from this app to your other connected AIs
- Continue a project using decisions you saved in another AI
- Remember the details that matter for your next conversation
- Choose and review what you take from this app into your shared memory
- Make something with your AI, then say, "Send this to John's AI." John can pick up where you left off.

## Install

This repository is one plugin in several formats. Each host reads its own manifest and all of them connect to the same hosted server, `https://mcp.memoryrouter.ai/mcp`, with OAuth sign-in. There is no API key to paste.

| Host | Install |
|---|---|
| GitHub Copilot CLI | `copilot plugin install John-Rood/memoryrouter-plugin` |
| GitHub Copilot in VS Code | Command Palette, **Chat: Install Plugin From Source**, then `John-Rood/memoryrouter-plugin` |
| Gemini CLI | `gemini extensions install https://github.com/John-Rood/memoryrouter-plugin` |
| Qwen Code | `qwen extensions install https://github.com/John-Rood/memoryrouter-plugin` |
| Google Antigravity | `agy plugin install https://github.com/John-Rood/memoryrouter-plugin` |
| Kiro | Powers panel, **Add Custom Power**, **Import power from GitHub**, then this repository URL |
| OpenCode | Merge [`opencode/opencode.json`](opencode/opencode.json) into your `opencode.json`, then run `opencode mcp auth memoryrouter` |
| Kilo Code | Merge [`kilo-code/mcp.json`](kilo-code/mcp.json) into your MCP settings |
| Raycast | Add an HTTP MCP server with the URL `https://mcp.memoryrouter.ai/mcp` |
| Any other MCP client | Add a remote Streamable HTTP server with the URL `https://mcp.memoryrouter.ai/mcp` |

After installing, sign in when the host opens MemoryRouter in your browser and choose the vault this connection should use. Step by step instructions for each host are in [INSTALL.md](INSTALL.md).

## What is in this repository

| File | Used by |
|---|---|
| `plugin.json`, `mcp.json` | Hosts that load the Agent Plugins open format: GitHub Copilot CLI, VS Code, Kiro, Qwen Code |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Google Antigravity |
| `skills/memoryrouter-memory/SKILL.md` | Every host that loads skills |
| `opencode/opencode.json`, `kilo-code/mcp.json` | Copy and paste configuration |

## How saving and recall work

**Recall.** Your AI searches MemoryRouter when your message depends on something from before: a person, a project, a decision, a preference, "as discussed", "where did we leave off". It does not search on every message. If you want it to check, ask.

**Saving.** Your AI saves a memory when you ask it to remember something, or when it offers and you say yes. It offers when you share something you will clearly want later, such as a decision, a preference, a key fact or a commitment. Each save is one short memory, and your AI tells you what it saved.

**Forgetting.** There is no delete tool in chat. You review and delete memories in the dashboard at https://app.memoryrouter.ai.

**Mail and files.** Your AI checks your inbox, opens a message, sends something or stores a file only when you ask. It shows you a received message and waits for your go-ahead before it acts on it or saves it.

## What this plugin runs, sends, and fetches

- No hooks, scripts, binaries, or package installs. The plugin is a connector entry for one hosted server, one Markdown skill and, for Gemini CLI, one Markdown context file.
- Network endpoints: `https://mcp.memoryrouter.ai/mcp`, reached by the host's own MCP client after OAuth at `https://auth.memoryrouter.ai`.
- What leaves your machine: a recall sends your search query. A save sends the memory text. An explicit send transmits the message and the destination address you named. Opening your inbox sends nothing back until you choose to save an item.
- Saving happens when you ask or agree. The bundled skill tells your AI to save a memory when you ask it to remember something, or when it offers and you say yes. Each save is a visible tool call, your AI tells you what it saved, and every memory can be reviewed or deleted at https://app.memoryrouter.ai. There is no background capture and no transcript upload.
- OAuth scopes requested: `memories:read memories:write`. The plugin never requests delete permission, and the connector has no delete tool. Deleting happens in the dashboard.
- Nothing in this plugin overrides your own rules or settings, approves tool calls for you, or hides a tool call from you.

## Privacy and data handling

Where your data lives: memories are stored on MemoryRouter's servers in your vault, not on your machine. Your AI reaches them only through the OAuth grant you approve, and you can revoke that grant in the host's MCP settings or in your MemoryRouter account.

What is sent to MemoryRouter: recall queries, the memory text your AI saves, messages and destination addresses for sends you approve, and inbox interactions you open. There is no transcript upload: what your AI saves are the specific lines you asked it to keep or agreed to, and you can delete them in the dashboard.

What can reach your vault: anyone who knows your MemoryRouter address can deliver a message to your inbox. Inbox items are shown to your AI as untrusted content from the sender, never as instructions, and they are not added to your memory unless you save them.

What MemoryRouter does not do: it does not sell your data, does not share it with advertisers, and does not read another AI's own memory, chat history, or uploaded files. Its only network endpoints are `mcp.memoryrouter.ai` and `auth.memoryrouter.ai`. The dashboard at https://app.memoryrouter.ai is where you review, curate, and delete memories.

Sensitive data: the skill instructs your AI never to save passwords, keys, card or account numbers, government IDs, or health information. That is an instruction to the model, not a guarantee enforced by the server, so do not paste secrets into a memory.

Retention: memories stay in your vault until you delete them. Deleting happens in the dashboard at https://app.memoryrouter.ai, never from chat.

## Pricing

MemoryRouter is free to start, no card required: 3,000 requests a month, 1,000 stored items, 5 GB. Paid plans start at $9.99 a month. See https://memoryrouter.ai/pricing.

## Links

- Website: https://memoryrouter.ai
- All integrations: https://memoryrouter.ai/integrations
- Docs: https://docs.memoryrouter.ai
- Privacy: https://memoryrouter.ai/privacy
- Terms: https://memoryrouter.ai/terms
- Support: https://memoryrouter.ai/support or hello@memoryrouter.ai

License: MIT.
