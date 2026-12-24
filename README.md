# IChatty

**IChatty** is a lightweight, native Rust (Axum) local chat interface for any OpenAI-compatible AI model or server. It serves an embedded web UI (no Node.js build step required), keeps all configuration and chat history on your machine, and enhances local models with tool-augmented research and evidence citations.

---

## Key Features

### Core Chat & Models
- **OpenAI-Compatible Proxy:** Connects to any local or self-hosted server exposing `POST /v1/chat/completions` with real-time SSE streaming.
- **Autonomous & Manual Tool Loop:** Supports server-side OpenAI-style tool calling when available, falling back to direct streaming otherwise.
- **Custom Assistant Profiles:** Configure multiple assistants with custom names, system prompts, and avatars (auto-resized 128×128 JPEG or emoji).
- **Isolated Chat History:** Local persistence with per-chat context isolation, editable titles, and real-time token tracking.

### Research & Workspace Tools
- **Cited Web & Doc Research:** Gathers evidence across sources and cites them inline (`[S1]`, `[S2]`, etc.), with support for parallel multi-source queries.
- **Local Library Search (`/arbol`):** Searches `.md` and `.txt` files inside a configured local folder.
- **Sandboxed Project Workspaces (`/create`):** Creates a dedicated folder per chat where the model can list, read, and write files (up to 1 MB) alongside a live, read-only file explorer.
- **Confirmed Command Execution (`/cmd`):** Plans shell commands first and executes them only after explicit UI confirmation.

### Interface & Observability
- **Rich UX:** Keyboard-navigable `/` command picker, independent toggles for reasoning and tool activity, live progress indicators, and optional desktop notifications.
- **Built-in Diagnostics:** Health checks, active context/token bar, per-chat in-memory API logs, and embedded Swagger UI.

---

## Architecture

```text
+---------------------------+        HTTP/SSE         +---------------------------+
|  Browser UI (static/)     | <---------------------> |  Rust Server (Axum)       |
|  index.html / app.js / css|  /api/*  +  / (assets)  |  app.rs / api.rs / ...    |
+-------------+-------------+                         +----+-----------------+----+
              |                                            |                 |
              | prompt / tool action                       |                 |
              v                                            v                 v
     +-------------------+                      +----------------+  +------------------+
     | /api/chat (SSE)   |                      |  tools.rs      |  |  storage.rs      |
     | /api/investigate  |--- executes -------->|  web / gh /    |  |  config + history|
     | /api/tools/*      |                      |  wiki / arxiv /|  |  ~/.local/share/ |
     +---------+---------+                      |  docs / arbol  |  |  ps4-ai/         |
               |                                +----------------+  +------------------+
               | OpenAI-compatible JSON/SSE
               v
    +---------------------------------------------+
    |  Local AI Server (OpenAI-compatible API)    |
    |  e.g., http://192.168.1.9:8080/v1           |
    +---------------------------------------------+
```

---

## Getting Started

### Prerequisites
- **Rust toolchain** (stable) with `cargo`.
- **An OpenAI-compatible AI server** reachable over HTTP (`POST /v1/chat/completions` and `GET /v1/models`).
- **OS:** Primarily targets Linux desktops (auto-launches a Chrome/Chromium app window or falls back to `xdg-open`).

### Quick Start (Development)
```bash
cargo run
```
By default, IChatty binds to `127.0.0.1:3847` (or selects a random free port if occupied and prints the URL).

### Release Build
```bash
cargo build --release
./target/release/ichatty
```

### Environment Variables
IChatty does **not** automatically load `.env` files (see `.env.example` for reference); export variables in your shell before running:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `LOCAL_AI_PORT` | `3847` | HTTP port for the UI and API. |
| `PS4_AI_PORT` | — | Legacy fallback port used only if `LOCAL_AI_PORT` is unset. |
| `RUST_LOG` | `info,tower_http=warn` | Tracing log filter (e.g., `RUST_LOG=debug`). |

---

## Usage & Slash Commands

Type a prompt to chat normally, or type `/` in the composer to open the interactive tool picker:

| Command | Action |
| :--- | :--- |
| `/web <query>` | Searches DuckDuckGo and reads top results. |
| `/gh <query>` | Searches GitHub repositories and extracts READMEs. |
| `/wiki <query>` | Fetches Wikipedia extracts (Spanish first, then English). |
| `/arxiv <query>` | Searches arXiv papers and abstracts. |
| `/docs <query>` | Runs documentation-focused searches (docs.rs, MDN, Python, etc.). |
| `/url <https://...>` | Fetches and extracts clean text from a specific URL. |
| `/arbol <query>` | Searches your local `.md` and `.txt` knowledge base. |
| `/multi <query>` | Queries multiple configured sources in parallel. |
| `/create` | Initializes a workspace directory for the current chat so the AI can read/write project files. |
| `/cmd <command>` | Generates a shell command plan (requires manual UI confirmation to run). |

---

## Configuration & Storage

All settings can be adjusted via the in-app **Configuration** modal:
- **Local AI API URL:** Base endpoint for your model server (default: `http://192.168.1.9:8080/v1`).
- **Library Path:** Directory scanned by `/arbol` (default: `~/Documents/AI_Library`).
- **Modes:** Configure default **Search Mode** (`auto`, `web`, `github`, `wikipedia`, `arxiv`, `docs`, `arbol`, `multi`), **Reasoning Mode** (`auto`, `on`, `off`), and active sources for `/multi`.

### Data & Logs
- **Persistent Data:** Saved to `~/.local/share/ps4-ai/storage.json` (retains the `ps4-ai` directory name via `dirs::data_local_dir()` for backwards compatibility).
- **In-Memory Logs:** `/api/logs` stores a rolling buffer (up to 200 entries) per chat ID for debugging. Logs are cleared when a chat is deleted.

---

## Security & Safety Notes

- **Command Execution (`/cmd`):** Runs locally via `bash -lc` inside the active chat's workspace with a **30-second timeout**. The workspace sets the working directory—it is **not a OS sandbox**. Always inspect planned commands before confirming.
- **File Restrictions:** Model file tools are strictly confined to relative paths within the active chat workspace (rejecting path traversal and symlink escapes) with a **1 MB** per-file limit.
- **Network Exposure:** IChatty has **no built-in authentication** and binds to `localhost` only. Do not expose it to untrusted networks, and only connect it to AI endpoints you trust.

---

## Development & Contributing

- **Architecture Details:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Adding Tools:** [`docs/TOOLS.md`](docs/TOOLS.md)
- **API Docs (Local):** `http://127.0.0.1:<port>/swagger-ui` and `/api-docs/openapi.json` (assets are embedded at compile time).

```bash
cargo fmt && cargo clippy && cargo test
```

Small, focused pull requests are welcome! Please review [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting, and ensure you do not commit personal paths, secrets, or local `storage.json` files.

> Curious about the story behind this project? Read [Vashuus Notes](vashuus.md).
