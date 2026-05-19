# Comunidade Krnl-AI

> Um runtime cognitivo para construir agentes locais com memória persistente, verificações de segurança, habilidades em evolução e ferramentas de desenvolvimento.

Krnl-AI Community é a edição aberta e local-first do Krnl-AI. Ela roda inteiramente em sua máquina sem exigir infraestrutura hospedada. Todo o estado é armazenado localmente via SQLite, e você pode trazer seu próprio provedor LLM (OpenAI, Ollama, Anthropic, etc.).

## Início Rápido

```bash
dotnet tool install -g KrnlAI.Cli
krnlai config set provider ollama
krnlai chat --local
```

## O Que Você Pode Construir

- Agentes locais com seu LLM preferido
- Memória persistente com SQLite e busca semântica
- Habilidades que podem ser criadas, refinadas, exportadas e instaladas
- Execução consciente de segurança com 20 regras fundamentais (R01-R20)
- Integrações com editores VS Code e Visual Studio
- Aplicativos desktop multiplataforma via WPF e Tauri

## Pacotes

| Pacote | Propósito |
|---------|-----------|
| `KrnlAI.Cli` | CLI local e TUI interativa |
| `KrnlAI.Sidecar` | Sidecar HTTP local para ferramentas e editores |
| `KrnlAI.Contracts` | DTOs e interfaces públicas |
| `KrnlAI.Embedded` | Kernel in-process para aplicativos comunitários |

## SDKs

| SDK | Linguagem | Origem |
|-----|-----------|--------|
| Python SDK | Python 3.10+ | `sdk/python/` |
| .NET SDK | netstandard2.0 | `sdk/dotnet/` |

## Mapa da Documentação

| Seção | Descrição |
|---------|-------------|
| [[01-Getting-Started/getting-started\|Primeiros Passos]] | Instalar, configurar, primeira execução |
| [[02-CLI/cli-reference\|Referência da CLI]] | Todos os comandos e opções da CLI |
| [[03-Architecture/architecture\|Arquitetura]] | Design do sistema e princípios |
| [[04-Cognitive-Cycle/cognitive-cycle\|Ciclo Cognitivo]] | Pipeline de processamento cognitivo de 10 etapas |
| [[05-Memory/memory-system\|Sistema de Memória]] | Memória episódica, semântica, operacional e emocional |
| [[06-Safety/safety-system\|Sistema de Segurança]] | 20 regras fundamentais, guarda adversarial, ética |
| [[07-Emotions/emotion-system\|Sistema Emocional]] | Modelo VAD, dor/recompensa, memória emocional |
| [[08-SDK/sdk-guide\|Guia do SDK]] | Documentação dos SDKs Python e .NET |
| [[09-API/sidecar-api\|API Sidecar]] | Referência dos endpoints da API HTTP |
| [[10-Desktop/desktop-apps\|Aplicativos Desktop]] | Aplicativos desktop WPF e Tauri |
| [[11-Editors/editor-extensions\|Extensões de Editor]] | Extensões para VS Code e Visual Studio |
| [[12-Samples/samples\|Exemplos]] | Projetos de exemplo e padrões |
| [[13-Integrations/integrations\|Integrações]] | LangChain, CrewAI, AutoGen, FastAPI |
| [[14-Contributing/contributing\|Contribuindo]] | Como contribuir com o projeto |

## Comunidade

- **GitHub Issues** — Relatórios de bug e solicitações de funcionalidades
- **GitHub Discussions** — Perguntas, ideias e demonstrações (quando habilitado)
- **Licença** — MIT
