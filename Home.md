# Krnl-AI

A cognitive runtime for building intelligent agents with persistent memory, safety checks, evolving skills, and developer tooling — all running locally.

---

## Getting Started

```bash
dotnet tool install -g KrnlAI.Cli
krnlai config set provider ollama
krnlai chat --local
```

---

## Documentation Map

| Section | Description |
|---------|-------------|
| [Welcome](Welcome.md) | Overview and community info |
| [Getting Started](01-Getting-Started-getting-started.md) | Install, configure, first run |
| [Configuration](01-Getting-Started-configuration.md) | Provider and store configuration |
| [CLI Reference](02-CLI-cli-reference.md) | All CLI commands and options |
| [TUI](02-CLI-tui.md) | Terminal UI reference |
| [Architecture](03-Architecture-architecture.md) | System design and principles |
| [Kernel vs Gateway](03-Architecture-kernel-vs-gateway.md) | Separation of powers |
| [Cognitive Cycle](04-Cognitive-Cycle-cognitive-cycle.md) | 10-step processing pipeline |
| [Memory System](05-Memory-memory-system.md) | Episodic, semantic, working, emotional |
| [Safety System](06-Safety-safety-system.md) | 20 fundamental rules, guardrails |
| [Emotion System](07-Emotions-emotion-system.md) | VAD model, pain/reward |
| [SDK Guide](08-SDK-sdk-guide.md) | Python and .NET SDK |
| [Sidecar API](09-API-sidecar-api.md) | HTTP API endpoints |
| [Desktop Apps](10-Desktop-desktop-apps.md) | WPF and Tauri apps |
| [Editor Extensions](11-Editors-editor-extensions.md) | VS Code and Visual Studio |
| [Samples](12-Samples-samples.md) | Example projects |
| [Integrations](13-Integrations-integrations.md) | LangChain, CrewAI, AutoGen |
| [Contributing](14-Contributing-contributing.md) | How to contribute |
| [Comparative Matrix](comparative-matrix.md) | Krnl-AI vs alternatives |

---

## License

MIT License — Krnl-AI Community
