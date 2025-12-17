# L8 OS

**Layer 8 Operating System** - A fully local AI-native OS stack.

Named after **Layer 8** - the human layer above the OSI model. L8 OS is designed to run AI workloads entirely on your hardware, with no cloud dependencies.

## The Vision

```
                                    EXTERNAL SERVICES
                                    (APIs, webhooks, etc.)
                                           ▲
                                           │
┌──────────────────────────────────────────┼──────────────────────────────────┐
│                               EZTHROTTLE │                                   │
│                                          │                                   │
│  • Retries with backoff    • Region racing (multi-region, first wins)       │
│  • 429 rate limiting       • Webhook callbacks                               │
│  • Circuit breakers        • Predictable delivery from chaos                 │
└──────────────────────────────────────────┼──────────────────────────────────┘
                                           │
┌──────────────────────────────────────────▼──────────────────────────────────┐
│                              YOUR APPLICATIONS                               │
│                    (agents, assistants, automation, RAG)                     │
└──────────────────────────────────────────┬──────────────────────────────────┘
                                           │
┌──────────────────────────────────────────▼──────────────────────────────────┐
│                            AGENT RUNTIMES                                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   McCoy     │  │   (Go)      │  │   (Rust)    │  │   (TS)      │         │
│  │  (Python)   │  │   Future    │  │   Future    │  │   Future    │         │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘         │
└──────────────────────────────────────────┬──────────────────────────────────┘
                                           │ MessagePack over IPC
┌──────────────────────────────────────────▼──────────────────────────────────┐
│                           GRANVILLE KERNEL                                   │
│                                                                              │
│  • Priority scheduling (critical → low)                                      │
│  • PII redaction (GDPR/HIPAA compliant)                                     │
│  • Multi-model load balancing                                                │
│  • GPU acceleration (Metal/CUDA)                                             │
│  • Pluggable drivers (llama.cpp, whisper, custom)                           │
│  • Cross-platform (macOS, Linux, Windows)                                   │
│  • Single static binary, no dependencies                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Why L8 OS?

**Privacy**: Your data never leaves your machine. No API calls, no cloud.

**Performance**: Native Zig kernel with zero GC pauses. Priority queue ensures critical tasks run first.

**Portability**: Single binary runs on laptops, servers, edge devices. Cross-compile to any platform.

**Extensibility**: Pluggable driver system. Bring your own inference backend.

**Reliability**: EZThrottle provides predictable async delivery across unreliable networks.

## Components

| Component | Language | Description | Status |
|-----------|----------|-------------|--------|
| [Granville](https://github.com/rjpruitt16/granville) | Zig | Inference kernel with scheduling, PII redaction, GPU, drivers | Beta |
| [McCoy](https://github.com/rjpruitt16/mccoy) | Python | Agent framework with tools, goals, workflows | Beta |
| [EZThrottle-Python](https://github.com/rjpruitt16/ezthrottle-python) | Python | Reliable HTTP with retries, rate limiting, region racing | Stable |
| [EZThrottle-Go](https://github.com/rjpruitt16/ezthrottle-go) | Go | Reliable HTTP with retries, rate limiting, region racing | Stable |
| [EZThrottle-Node](https://github.com/rjpruitt16/ezthrottle-node) | TypeScript | Reliable HTTP with retries, rate limiting, region racing | Stable |
| Future agent runtimes | Go, Rust, TS | High-performance agent runtimes | Planned |

## Quick Start

```bash
# Install everything (Granville + McCoy + starter model)
curl -sSL https://raw.githubusercontent.com/rjpruitt16/granville/main/install.sh | bash

# Terminal 1: Start the inference server
granville serve ~/.granville/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf

# Terminal 2: Chat with your local AI
mccoy chat
```

## Build an Agent

```python
from mccoy import McCoy, tool

app = McCoy()

@tool(description="Search the web for information")
def search(query: str) -> str:
    # Your search implementation
    return results

@tool(description="Send an email")
def send_email(to: str, subject: str, body: str) -> str:
    # Your email implementation
    return "Email sent"

# Create a conversation
conv = app.conversation()
conv.add_user_message("Find flights to NYC and email me the best options")

# Set a goal and let the agent work
goal = app.goal("Find and email flight options", conversation=conv)
app.run(goal)
```

## Reliable HTTP with EZThrottle

When your agents need to call external APIs, EZThrottle handles the chaos:

```python
from ezthrottle import EZThrottle

client = EZThrottle()

# Automatic retries, 429 handling, region racing
response = client.post(
    "https://api.example.com/send",
    json={"to": "user@example.com", "body": "Hello!"},
    regions=["us-east", "us-west", "eu-west"],  # Race regions, first wins
)
```

EZThrottle turns chaotic networks into predictable delivery:
- **Region racing**: Send to multiple regions, accept first success
- **429 rate limiting**: Automatic backoff when rate limited
- **Retries with backoff**: Exponential backoff on failures
- **Circuit breakers**: Stop hammering failing services
- **Webhook callbacks**: Async operations with reliable delivery

## Architecture Deep Dive

### Granville Kernel

The kernel handles:
- **Socket Server**: Accepts MessagePack requests over Unix socket (or named pipe on Windows)
- **Priority Queue**: CRITICAL > HIGH > NORMAL > LOW scheduling
- **PII Redaction**: Strips emails, phones, SSNs, names, addresses, credit cards before inference
- **Multi-Model**: Load balance across multiple models with sticky sessions
- **GPU Acceleration**: Metal on macOS, CUDA on Linux
- **Driver Interface**: C ABI for pluggable backends

### Agent Runtimes

Runtimes provide:
- **Tool Registration**: `@tool` decorator for Python, similar patterns for other languages
- **Goal Management**: Set objectives, track progress, handle success/failure
- **Conversation State**: Multi-turn context management
- **Async Workflows**: Long-running tasks with webhook callbacks

### Protocol

All communication uses MessagePack over IPC:

```json
// Request
{
  "id": "uuid",
  "text": "user prompt",
  "callback": "/tmp/client.sock",
  "ranked": true,
  "max_tokens": 256
}

// Response (to callback)
{
  "id": "uuid",
  "tool_id": "__chat__",
  "tool_input_json": "[\"AI response here\"]",
  "priority": "NORMAL"
}
```

## Naming

The components are named after African American inventors:

- **Granville T. Woods** (1856-1910) - "Black Edison", held 60+ patents for railroad and electrical systems
- **Elijah McCoy** (1844-1929) - Invented automatic lubrication systems, origin of "the real McCoy"

## Roadmap

- [x] Granville: Inference + priority scheduling
- [x] Granville: PII redaction
- [x] Granville: Driver system (granville-llama)
- [x] Granville: Multi-model load balancing
- [x] Granville: GPU acceleration (Metal/CUDA)
- [x] McCoy: Tool registration + execution
- [x] McCoy: Goal-based agent loop
- [x] McCoy: Granville integration
- [x] EZThrottle: Retries, rate limiting, region racing
- [x] EZThrottle: Multi-language SDKs (Python, Go, Node)
- [ ] McCoy: Persistent conversation storage
- [ ] Additional agent runtimes (Go, Rust, TypeScript)
- [ ] Voice pipeline (whisper + TTS drivers)

## License

Each component has its own license:
- **Granville**: MIT
- **McCoy**: L8DL (Layer8 Data License) - Free to use, license required to sell data
- **EZThrottle**: See individual repo licenses

---

*Built for humans who want AI that respects their privacy and runs on their terms.*
