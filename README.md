# JARVIS — Local AI Assistant

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-00d4ff?style=flat&logo=python" alt="Python" />
  <img src="https://img.shields.io/badge/License-MIT-00d4ff?style=flat" alt="License" />
  <img src="https://img.shields.io/badge/Status-BETA-00d4ff?style=flat" alt="Status" />
  <img src="https://img.shields.io/badge/Ollama-Ready-00d4ff?style=flat&logo=ollama" alt="Ollama" />
</p>

---

## Overview

JARVIS is a command-line AI assistant that runs entirely against a **local** LLM served by
[Ollama](https://ollama.com). It combines conversation, tool use, persistent memory, text
speech and voice input in a single package:

```
user input ──► agent ──► skill match? ──► skill.execute()
                  │
                  ├──► Ollama (llama3.2 by default)
                  ├──► tool call ──► system / files / web / math
                  ├──► ChromaDB memory (conversations, facts, tasks)
                  └──► pyttsx3 TTS  (+ SpeechRecognition for --voice)
```

No API keys are required for the core experience — only a running Ollama daemon.

## Features

| Module | Status | Description |
|:-------|:-------|:------------|
| Ollama integration | ACTIVE | Streaming chat against a local model (`jarvis/llm.py`) |
| Skills | ACTIVE | Intent-matched skills: `code`, `reminder`, `notes` (`jarvis/skills.py`) |
| Memory | ACTIVE | ChromaDB-backed recall of conversations, facts and tasks (`jarvis/memory.py`) |
| System tools | ACTIVE | System info, process list/kill, shell, open app/URL (`jarvis/tools.py`) |
| File tools | ACTIVE | List/read/write/search — writes restricted to Documents, Downloads, Desktop |
| Web tools | ACTIVE | Web search (BeautifulSoup) and weather (needs an OpenWeather key) |
| Utilities | ACTIVE | Time, clipboard, sandboxed AST math evaluator |
| Voice output | BETA | `pyttsx3` text-to-speech |
| Voice input | BETA | `SpeechRecognition` + PyAudio microphone capture |

## Requirements

- Python 3.9+ (verified on CPython 3.12)
- [Ollama](https://ollama.com/download) installed and running (`ollama serve`)
- A pulled model, e.g. `ollama pull llama3.2`
- Microphone (only for `--voice`); PortAudio via `PyAudio`

## Installation

```bash
git clone https://github.com/alizafarbati/Jarvis.git
cd Jarvis
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

Or use the Makefile / Docker shortcuts:

```bash
make install     # pip install -r requirements.txt
make setup       # create venv + install
make check       # verify the Ollama connection and model
make test        # run the unit tests
make docker-build && make docker-run
```

## Quick Start

```bash
# 1. Start the model server
ollama serve
ollama pull llama3.2

# 2. Talk to JARVIS
python main.py

# Single command, no REPL
python main.py --command "what is my cpu usage"

# Voice-controlled mode (microphone + speaker)
python main.py --voice

# Inspect local models
python main.py --list-models

# Override the model for one session
python main.py --model qwen2.5
```

After `pip install -e .` the same entry point is available as the `jarvis` command.

### CLI reference

| Flag | Description |
|:-----|:------------|
| `--voice`, `-v` | Enable voice-control mode |
| `--command`, `-c TEXT` | Execute one command and exit |
| `--model`, `-m TEXT` | Ollama model to use (default: `llama3.2`) |
| `--list-models` | Print available Ollama models and exit |

If Ollama cannot be reached, the CLI prints install/serve/pull instructions and exits
non-zero — unless `--command` was given, in which case it still attempts the single command.

## Configuration

Configuration is read from environment variables (a `.env` file is loaded automatically via
`python-dotenv`). Copy `.env.example` to `.env`:

| Variable | Default | Purpose |
|:---------|:--------|:--------|
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama API endpoint |
| `OLLAMA_MODEL` | `llama3.2` | Default model |
| `VOICE_ENGINE` | `pyttsx3` | TTS backend |
| `VOICE_RATE` | `175` | Words per minute |
| `VOICE_VOLUME` | `1.0` | 0.0–1.0 |
| `WAKE_WORD` | `jarvis` | Wake word for voice mode |
| `DOWNLOADS_PATH` | `~/Downloads` | Allowed read/write root |
| `DOCUMENTS_PATH` | `~/Documents` | Allowed read/write root |
| `OPENWEATHER_API_KEY` | *(empty)* | Enables `get_weather` |
| `NEWS_API_KEY` | *(empty)* | Reserved for news features |

The memory store is created at `jarvis/memory/` on first run.

## Project Structure

```
Jarvis/
├── main.py                 # CLI entry point (argparse, Ollama pre-flight check)
├── jarvis/
│   ├── __init__.py         # version metadata
│   ├── agent.py            # Agent loop: skills → tools → LLM → memory
│   ├── config.py           # dataclass Config loaded from environment
│   ├── llm.py              # Ollama client (chat, streaming, model listing)
│   ├── memory.py           # ChromaDB: conversations, facts, tasks
│   ├── skills.py           # Skill ABC + code/reminder/notes skills
│   ├── tools.py            # SystemTools, FileTools, WebTools, UtilityTools
│   └── voice.py            # pyttsx3 TTS + SpeechRecognition input
├── examples/
│   ├── basic_usage.py      # chat, tools, voice, prompt, memory snippets
│   └── custom_skill.py     # writing and registering your own skill
├── tests/                  # unittest suite for skills and tools
├── Dockerfile · docker-compose.yml · Makefile
├── requirements.txt · setup.py · .env.example
└── SECURITY.md · LICENSE
```

## Testing

```bash
python -m pytest tests/ -q     # 12 passed
# or
python -m unittest discover -s tests -v
```

The suite covers skill detection/extraction, note storage, `SkillsManager` dispatch,
`MathSafeEvaluator` hardening, and the file-tool path allow-list. It does **not** require a
running Ollama instance.

## Troubleshooting

| Symptom | Cause / Fix |
|:--------|:------------|
| `Cannot connect to Ollama` | Start `ollama serve`, then `ollama pull llama3.2` |
| `Model 'llama3.2' not found` | `ollama pull llama3.2`, or pass `--model <tag>` |
| `PyAudio` fails to build | Windows: use CPython 3.12 wheels or `pip install pipwin && pipwin install pyaudio`. Debian/Ubuntu: `sudo apt install portaudio19-dev`. macOS: `brew install portaudio`. Voice input only — everything else works without it |
| `pyaudio` install fails on a fresh 3.12 venv | Install build tooling first: `pip install setuptools wheel` (3.12 venvs no longer bundle setuptools) |
| No sound from TTS | Linux needs `espeak`/`libespeak1`; macOS uses the system voice |
| `chromadb` import is slow on first run | It initialises a persistent store under `jarvis/memory/` |
| `Access denied: path must be within Documents, Downloads, or Desktop` | `write_file` refuses paths outside the allow-list by design |

## Security

See [SECURITY.md](SECURITY.md). Notable properties:

- `FileTools.write_file` refuses any path outside Documents / Downloads / Desktop.
- `MathSafeEvaluator` walks the AST and rejects anything other than numeric arithmetic.
- `SystemTools.run_command` executes shell commands — this is intentional and powerful;
  the assistant can run local commands, so treat its input source as trusted.
- All inference is local; no conversation data leaves the machine.

## Contributing

See [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md). Pull requests are welcome.

## License

MIT — see [LICENSE](LICENSE).

---

*Built with care by Ali Zafar.*
