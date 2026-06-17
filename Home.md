# Krnl-AI

A cognitive runtime for building intelligent agents with persistent memory, safety checks, evolving skills, developer tooling, and peer-to-peer desktop flows — all running locally.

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
| [Welcome](Welcome) | Overview and community info |
| [Getting Started](01-Getting-Started-getting-started) | Install, configure, first run |
| [Configuration](01-Getting-Started-configuration) | Provider and store configuration |
| [CLI Reference](02-CLI-cli-reference) | All CLI commands and options |
| [TUI](02-CLI-tui) | Terminal UI reference |
| [Architecture](03-Architecture-architecture) | System design and principles |
| [Kernel vs Gateway](03-Architecture-kernel-vs-gateway) | Separation of powers |
| [Cognitive Cycle](04-Cognitive-Cycle-cognitive-cycle) | 10-step processing pipeline |
| [Memory System](05-Memory-memory-system) | Episodic, semantic, procedural, working, emotional, autobiographical, prospective |
| [Safety System](06-Safety-safety-system) | 20 fundamental rules, guardrails |
| [Emotion System](07-Emotions-emotion-system) | VAD model, pain/reward |
| [SDK Guide](08-SDK-sdk-guide) | Python and .NET SDK |
| [Sidecar API](09-API-sidecar-api) | HTTP API endpoints and P2P signaling |
| [Desktop Apps](10-Desktop-desktop-apps) | WPF and Tauri apps, API keys, privacy, and P2P |
| [Editor Extensions](11-Editors-editor-extensions) | VS Code and Visual Studio |
| [Samples](12-Samples-samples) | Example projects |
| [Integrations](13-Integrations-integrations) | LangChain, CrewAI, AutoGen |
| [Contributing](14-Contributing-contributing) | How to contribute |
| [Comparative Matrix](comparative-matrix) | Krnl-AI vs alternatives |

---

## License

MIT License — Krnl-AI Community
