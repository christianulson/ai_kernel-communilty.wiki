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
| [Getting Started](01-Getting-Started/index.md) | Install, configure, first run |
| [CLI Reference](02-CLI/index.md) | All CLI commands and options |
| [Architecture](03-Architecture/index.md) | System design and principles |
| [Cognitive Cycle](04-Cognitive-Cycle/index.md) | 10-step cognitive processing pipeline |
| [Memory System](05-Memory/index.md) | Episodic, semantic, working, emotional memory |
| [Safety System](06-Safety/index.md) | 20 fundamental rules, adversarial guard, ethics |
| [Emotion System](07-Emotions/index.md) | VAD model, pain/reward, emotional memory |
| [SDK Guide](08-SDK/index.md) | Python and .NET SDK documentation |
| [Sidecar API](09-API/index.md) | HTTP API endpoints reference |
| [Desktop Apps](10-Desktop/index.md) | WPF and Tauri desktop applications |
| [Editor Extensions](11-Editors/index.md) | VS Code and Visual Studio extensions |
| [Samples](12-Samples/index.md) | Example projects and patterns |
| [Integrations](13-Integrations/index.md) | LangChain, CrewAI, AutoGen, FastAPI |
| [Contributing](14-Contributing/index.md) | How to contribute to the project |

## Community

- **GitHub Issues** — Bug reports and feature requests
- **GitHub Discussions** — Q&A, ideas, and showcase (when enabled)
- **License** — MIT
