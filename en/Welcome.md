# Krnl-AI Community

> A cognitive runtime for building local-first agents with persistent memory, safety checks, evolving skills, and developer tooling.

Krnl-AI Community is the open, local-first edition of Krnl-AI. It runs entirely on your machine without requiring hosted infrastructure. All state is stored locally via SQLite, and you can bring your own LLM provider (OpenAI, Ollama, Anthropic, etc.).

## Quick Start

```bash
dotnet tool install -g KrnlAI.Cli
krnlai config set provider ollama
krnlai chat --local
```

## What You Can Build

- Local agents with your preferred LLM
- Persistent memory backed by SQLite with semantic search
- Skills that can be created, refined, exported, and installed
- Safety-aware execution with 20 fundamental rules (R01-R20)
- Editor integrations for VS Code and Visual Studio
- Cross-platform desktop apps via WPF and Tauri

## Packages

| Package | Purpose |
|---------|---------|
| `KrnlAI.Cli` | Local CLI and interactive TUI |
| `KrnlAI.Sidecar` | Local HTTP sidecar for tools and editors |
| `KrnlAI.Contracts` | Public DTOs and interfaces |
| `KrnlAI.Embedded` | In-process kernel for community apps |

## SDKs

| SDK | Language | Source |
|-----|----------|--------|
| Python SDK | Python 3.10+ | `sdk/python/` |
| .NET SDK | netstandard2.0 | `sdk/dotnet/` |

## Documentation Map

| Section | Description |
|---------|-------------|
| [[01-Getting-Started/getting-started\|Getting Started]] | Install, configure, first run |
| [[02-CLI/cli-reference\|CLI Reference]] | All CLI commands and options |
| [[03-Architecture/architecture\|Architecture]] | System design and principles |
| [[04-Cognitive-Cycle/cognitive-cycle\|Cognitive Cycle]] | 10-step cognitive processing pipeline |
| [[05-Memory/memory-system\|Memory System]] | Episodic, semantic, working, emotional memory |
| [[06-Safety/safety-system\|Safety System]] | 20 fundamental rules, adversarial guard, ethics |
| [[07-Emotions/emotion-system\|Emotion System]] | VAD model, pain/reward, emotional memory |
| [[08-SDK/sdk-guide\|SDK Guide]] | Python and .NET SDK documentation |
| [[09-API/sidecar-api\|Sidecar API]] | HTTP API endpoints reference |
| [[10-Desktop/desktop-apps\|Desktop Apps]] | WPF and Tauri desktop applications |
| [[11-Editors/editor-extensions\|Editor Extensions]] | VS Code and Visual Studio extensions |
| [[12-Samples/samples\|Samples]] | Example projects and patterns |
| [[13-Integrations/integrations\|Integrations]] | LangChain, CrewAI, AutoGen, FastAPI |
| [[14-Contributing/contributing\|Contributing]] | How to contribute to the project |

## Community

- **GitHub Issues** — Bug reports and feature requests
- **GitHub Discussions** — Q&A, ideas, and showcase (when enabled)
- **License** — MIT
