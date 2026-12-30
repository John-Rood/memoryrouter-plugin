# Install MemoryRouter

Every host below connects to the same hosted server, `https://mcp.memoryrouter.ai/mcp`, over Streamable HTTP with OAuth. You sign in in your browser and choose a vault. Do not paste a Memory Key into a headers field: the server accepts OAuth access tokens only.

You need a MemoryRouter account. MemoryRouter is free to start, no card required: 3,000 requests a month, 1,000 stored items, 5 GB. Paid plans start at $9.99 a month.

## GitHub Copilot CLI

```
copilot plugin install John-Rood/memoryrouter-plugin
```

Start `copilot`, run `/mcp`, select `memoryrouter` and complete sign-in.

## GitHub Copilot in VS Code

1. Open the Command Palette and run **Chat: Install Plugin From Source**.
2. Enter `John-Rood/memoryrouter-plugin`.
3. When VS Code asks to authenticate with MemoryRouter, allow it, sign in and choose a vault.

## Gemini CLI

```
gemini extensions install https://github.com/John-Rood/memoryrouter-plugin
```

Start Gemini CLI from a trusted folder and run:

```
/mcp auth memoryrouter
```

The extension adds the server, the skill and a `GEMINI.md` context file that tells the model when to search and when to save. Guide: https://docs.memoryrouter.ai/gemini-cli

## Qwen Code

```
qwen extensions install https://github.com/John-Rood/memoryrouter-plugin
```

Qwen Code reads the Gemini CLI extension manifest in this repository. Complete sign-in from `/mcp`.

## Google Antigravity

```
agy plugin install https://github.com/John-Rood/memoryrouter-plugin
```

Or open MCP settings and add a server with the URL `https://mcp.memoryrouter.ai/mcp`. Guide: https://memoryrouter.ai/antigravity

## Kiro

Open the Powers panel, choose **Add Custom Power**, then **Import power from GitHub**, and paste `https://github.com/John-Rood/memoryrouter-plugin`. Kiro loads the root `plugin.json`, `mcp.json` and the skill.

## OpenCode

Merge `opencode/opencode.json` from this repository into `opencode.json` in your project, or into `~/.config/opencode/opencode.json` for every project. Then run:

```
opencode mcp auth memoryrouter
```

Guide: https://docs.memoryrouter.ai/opencode

## Kilo Code

Open the MCP settings in Kilo Code and merge `kilo-code/mcp.json` from this repository. Guide: https://memoryrouter.ai/memory/kilo-code

## Raycast

Open **Manage MCP Servers**, choose **Add Server**, pick HTTP and enter `https://mcp.memoryrouter.ai/mcp`. Raycast opens the MemoryRouter sign-in.

## Check that it works

Use a made-up fact, not a secret.

1. Ask: "Store this in MemoryRouter: the demo project's release phrase is ORCHID-7419." Check that the `store_memory` call succeeded.
2. Start a new session.
3. Ask: "Search MemoryRouter for the demo project's release phrase."
4. The `search_memories` result should contain `ORCHID-7419`.

## Switch vaults or disconnect

One connection is bound to one vault. To switch, sign out of the `memoryrouter` server in the host's MCP settings, sign in again and choose another vault. You can also revoke the connection in your MemoryRouter account at https://app.memoryrouter.ai.

Support: https://memoryrouter.ai/support or hello@memoryrouter.ai
