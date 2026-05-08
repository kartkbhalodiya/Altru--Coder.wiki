# Altru Coder Wiki

Altru Coder is an open-source AI coding agent for VS Code and CLI workflows. It helps developers plan, generate, edit, debug, and review code using local workspace tools and user-selected AI models.

## Support

| Channel | Link |
|---|---|
| WhatsApp | https://chat.whatsapp.com/J0XfY7LF9RDDNQN54CQOTY |
| Email | altru.coder.ai@gmail.com |
| Repository | https://github.com/kartkbhalodiya/Altru--Coder |

## How Altru Coder Works

```mermaid
flowchart TD
  A["User"] --> B["Altru Coder UI"]
  B --> C["Local Altru Server"]
  C --> D["Agent Runtime"]
  D --> E["Selected AI Model"]
  D --> F["Tools"]

  F --> G["Read Files"]
  F --> H["Edit Code"]
  F --> I["Run Commands"]
  F --> J["Search Workspace"]
  F --> K["Check Errors"]

  E --> L["Reasoning"]
  G --> L
  H --> L
  I --> L
  J --> L
  K --> L

  L --> M["Response + Code Changes"]
  M --> B
```

## Core Features

| Feature | Description |
|---|---|
| AI chat coding | Ask for fixes, refactors, file creation, explanations, and implementation plans. |
| VS Code sidebar | Main UI for chat, models, modes, settings, and tool output. |
| CLI support | Run Altru Coder from the terminal for local agent workflows. |
| Local server | Uses a local `altru-coder serve` process for extension communication. |
| Multiple modes | Code, Ask, Debug, Orchestrator, and Plan modes. |
| Provider setup | Add API keys, select providers, fetch models, and save models locally. |
| Model picker | Shows locally saved models in the chat model selector. |
| Prompt enhancement | Improves rough prompts before execution. |
| Agent tools | Read files, edit files, run commands, search workspace, and inspect diagnostics. |
| Glass UI | Polished VS Code webview styling with rounded chat surfaces. |
| Mermaid support | Renders diagrams in chat responses. |

## Main Tools

| Tool | Purpose |
|---|---|
| `read` | Read files from the workspace. |
| `write` | Create or replace files. |
| `edit` | Modify existing files. |
| `bash` | Run terminal commands. |
| `glob` | Find files by pattern. |
| `grep` | Search text across the repo. |
| `diagnostics` | Read editor/compiler errors. |
| `webfetch` | Fetch web page content. |
| `websearch` | Search the web when needed. |
| `todo` | Track multi-step work. |
| `plan` | Create implementation plans. |
| `question` | Ask user for required choices. |

## Modes

| Mode | Use |
|---|---|
| Code | Implement code only when requested. |
| Ask | Explain and answer without changing files. |
| Debug | Investigate bugs, logs, and errors. |
| Orchestrator | Break large work into steps. |
| Plan | Produce a plan before implementation. |

## Provider Flow

1. Open Altru Coder settings.
2. Go to Models.
3. Select Add model.
4. Pick a provider.
5. Enter API key.
6. Select built-in model or fetch available models.
7. Save.
8. Saved model appears in the chat model picker.

## Supported Provider Examples

| Provider | Example models |
|---|---|
| OpenAI | GPT-5 Codex, GPT-5, GPT-4.1 |
| OpenRouter | Claude, GPT, Gemini, DeepSeek |
| Google Gemini | Gemini Pro, Gemini Flash |
| NVIDIA NIM | Qwen3 Coder, GLM-4.7, Kimi K2 |
| DeepSeek | DeepSeek Chat, DeepSeek Reasoner |
| Mistral | Mistral Large, Codestral |
| Groq | Llama, Mixtral, Gemma |
| xAI | Grok Code, Grok Fast |
| Ollama | Local Llama and Qwen models |
| LM Studio | Local OpenAI-compatible models |

## Development Commands

```bash
bun install
bun run dev
bun run extension
bun run extension -- --no-build
bun run typecheck
bun run lint
```

## Troubleshooting

| Problem | Fix |
|---|---|
| Extension does not launch | Run `bun run extension` from repo root. |
| Build is slow | Use `bun run extension -- --no-build` after first build. |
| `altru-coder.exe` locked on Windows | Close old Extension Development Host or stop stale `altru-coder.exe serve`. |
| Saved model not visible | Reopen model picker or restart extension host. |
| Provider fetch fails | Check API key, base URL, and provider endpoint. |

## Contributing

Good contributions include:

| Area | Examples |
|---|---|
| UI | Better settings layout, chat polish, accessible controls. |
| Providers | New provider presets, logos, model fetch fixes. |
| Agent behavior | Better mode prompts and tool usage. |
| Docs | Setup guides, troubleshooting, examples. |
| Tests | Provider persistence, prompt behavior, CLI checks. |

## Security

Altru Coder can run commands and edit files. Treat it like a local development tool with real system access.

For security issues, follow `SECURITY.md`.
For normal support, use WhatsApp or email.
