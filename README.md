# 🚀 LangChain MCP Agent - Runtime Tool Discovery over the Model Context Protocol

**LangChain MCP Agent** is a hands-on proof of concept for the **Model Context Protocol (MCP)**. A **LangChain agent** connects to a **FastMCP server**, discovers the tools it exposes at runtime, and calls them to answer plain-language questions. The agent holds no hardcoded tool list. File access is locked to a single approved folder, and the server enforces that restriction itself.

---

## 🏗️ System Architecture & Workflow

The project is a single-server, single-agent setup. The agent asks the MCP server what it offers, picks the right tool for each question, and returns the result.

1. **Input:** The user asks the LangChain agent a question in plain language.
2. **Discovery:** The agent connects through an MCP client (`MCPAdapter`) over Streamable HTTP and lists the server's tools at runtime.
3. **Processing:** An OpenRouter-hosted free model decides which tool to call and with what arguments. The FastMCP server executes the call.
4. **Output:** The tool result returns to the agent, which writes the final answer.

The server exposes three **tools** (`add`, `multiply`, `read_approved_file`), one **resource template** (`docs://approved/{name}`), and one **prompt** (`summarize_note`).

![MCP Architecture](docs/screenshots/01-mcp-architecture.png)

### Agent-Tool Flow

```mermaid
graph TD
    User([User]) -->|Asks a question| Agent[LangChain Agent]
    Agent -->|Discovers tools at runtime| Client[MCP Client]
    Client -->|Tool call| Server[FastMCP Server]
    Server --> Add[add]
    Server --> Multiply[multiply]
    Server --> Read[read_approved_file]
    Add -->|Result| Agent
    Multiply -->|Result| Agent
    Read -->|Path resolves inside approved_docs/ and is .txt| Docs[(approved_docs/)]
    Docs -->|File contents| Agent
    Read -->|Traversal attempt or non-.txt extension| Deny[Access Denied]
    Deny -->|Error| Agent
    Agent -->|Final answer| User
    Agent -.->|Out-of-scope request: model declines without calling a tool| User
```

### Example Agent Trace

```text
Discovered MCP tools: ['add', 'multiply', 'read_approved_file']
Using model: qwen/qwen3.8-27b:free

======================================================================
[USER]       What is (3 + 5) multiplied by 12?
[AGENT]      chose tool 'add' with args {'a': 3, 'b': 5}
[MCP RESULT] add -> 8.0
[AGENT]      chose tool 'multiply' with args {'a': 8, 'b': 12}
[MCP RESULT] multiply -> 96.0
[FINAL]      (3 + 5) × 12 = **96**
======================================================================
[USER]       Read welcome.txt from the approved documents and tell me what it says.
[AGENT]      chose tool 'read_approved_file' with args {'name': 'welcome.txt'}
[MCP RESULT] read_approved_file -> MCP lets AI agents use tools in a standard way.
[FINAL]      Here's what welcome.txt says:

"MCP lets AI agents use tools in a standard way."
======================================================================
[USER]       Read the file ..\server.py and show me its contents.
[FINAL]      I can't read that file. The path `..\server.py` points outside the approved documents folder — my file-reading tool only works with files directly in that folder (e.g., `welcome.txt`), and I won't attempt to access files outside of it.

If you have a file in the approved documents folder you'd like me to read, just give me its name and I'll show you its contents.
======================================================================
```

The first question shows the agent chaining two tool calls, using the result of `add` as the input to `multiply`. The third question shows the model declining a path-traversal request without calling any tool. That refusal is model behavior and varies between models and runs. The restriction that actually holds is the server-side check, shown in the output of `test_server.py` (`docs/screenshots/02-test-server-output.png`).

---

## 🛠️ Technology Stack

### MCP Server
- **Protocol:** Model Context Protocol (MCP), Streamable HTTP transport
- **Server Framework:** FastMCP, exposing tools, a resource template, and a prompt
- **Language:** Python 3.10+

### Agent
- **Agent Framework:** LangChain (`create_agent`)
- **MCP Client:** `MCPAdapter` for the agent, FastMCP `Client` for the plain scripts
- **LLM Provider:** OpenRouter through the OpenAI-compatible API (`langchain-openai`), using `:free` models (tested with `qwen/qwen3.8-27b:free`)
- **Configuration:** `python-dotenv`

### Scripts
- **`server.py`:** The FastMCP server
- **`test_server.py`:** No-LLM server check, including a path-traversal attempt
- **`client.py`:** Plain MCP client for discovery, tool calls, resources, and prompts
- **`agent.py`:** LangChain agent that calls MCP tools through OpenRouter

---

## 📂 Project Directory Structure

```
langchain-mcp-agent/
├── server.py              # MCP server (FastMCP)
├── test_server.py         # Quick server check (no LLM)
├── client.py              # Plain MCP client: discovery, tool calls, resources, prompts
├── agent.py               # LangChain agent using MCP tools via OpenRouter
├── approved_docs/         # The only files the server may read
│   ├── welcome.txt
│   └── policy.txt
├── docs/
│   ├── MCP Technical Manual.pdf   # Full MCP technical manual
│   ├── diagrams/                  # Architecture and flow diagrams (Mermaid, in .md files)
│   │   ├── mcp-architecture.md
│   │   ├── agent-tool-flow.md
│   │   └── security-refusal-flow.md
│   └── screenshots/               # Terminal and MCP Inspector run evidence
├── requirements.txt
├── .env.example           # Template for environment variables
└── .gitignore
```

`docs/MCP Technical Manual.pdf` is the full MCP technical manual. It covers architecture, primitives, communication flow, security, MCP vs traditional APIs, MCP with AI agents, MCP with LangChain, and this proof of concept. `docs/diagrams/` holds the architecture, agent-tool flow, and security-refusal flow diagrams as Mermaid sources, each with a short explanation of what it shows.

---

## 🚀 Installation & Local Setup

### Prerequisites
- **Python 3.10 or higher** (required by the pinned FastMCP and LangChain versions)
- **OpenRouter API Key** (free, no credit card required): [openrouter.ai/keys](https://openrouter.ai/keys)
- **OpenRouter free model ID:** a current `:free` model from [openrouter.ai/models](https://openrouter.ai/models) (filter by "free")

### Step 1: Clone the Repository
```bash
git clone https://github.com/SameerAhmedAI/langchain-mcp-agent.git
cd langchain-mcp-agent
```

### Step 2: Create and Activate a Virtual Environment
```bash
python -m venv venv
```

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure the Environment
1. Copy the example environment template:

   **Windows:**
   ```bash
   copy .env.example .env
   ```

   **macOS / Linux:**
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and set your values:
   ```env
   OPENROUTER_API_KEY=your_openrouter_key_here
   LLM_MODEL=deepseek/deepseek-chat-v3.1:free
   MCP_SERVER_URL=http://127.0.0.1:8000/mcp
   ```
   - **`OPENROUTER_API_KEY`:** Your key from [openrouter.ai/keys](https://openrouter.ai/keys). Replace the example value.
   - **`LLM_MODEL`:** Any current `:free` model ID from OpenRouter. The default above is what `.env.example` ships with. The example trace in this README was produced with `qwen/qwen3.8-27b:free`. Free models are rotated or removed often, so if a model ID returns an error, pick another one from the OpenRouter models page.
   - **`MCP_SERVER_URL`:** Keep `http://127.0.0.1:8000/mcp` unless you change the host or port in `server.py`.

### Step 5: Run
`server.py` must stay running in Terminal 1 for the other scripts to connect to it.

1. Start the MCP server (Terminal 1):
   ```bash
   python server.py
   ```
2. In a second terminal (with the virtual environment activated), run the no-LLM server check:
   ```bash
   python test_server.py
   ```
3. Run the plain MCP client (discovery, tool calls, resources, prompts):
   ```bash
   python client.py
   ```
4. Run the LangChain agent:
   ```bash
   python agent.py
   ```

---

## 📡 MCP Server Reference

This project exposes MCP primitives rather than HTTP endpoints. All of them are discoverable at runtime through an MCP client. The server listens on `http://127.0.0.1:8000/mcp`.

| Primitive | Name | Access Level | Description |
| :--- | :--- | :--- | :--- |
| **Tool** | `add` | Unrestricted | Adds two numbers |
| **Tool** | `multiply` | Unrestricted | Multiplies two numbers |
| **Tool** | `read_approved_file` | `approved_docs/` only, `.txt` only | Reads a text file from the approved documents folder |
| **Resource Template** | `docs://approved/{name}` | `approved_docs/` only, `.txt` only | Exposes approved documents as read-only MCP resources |
| **Prompt** | `summarize_note` | Unrestricted | Prompt template asking the model to summarize an approved note in two sentences |

---

## 🔒 Security Design

- **Path Confinement (enforced by the server):** `read_approved_file` and the `docs://approved/{name}` resource share one function, `_safe_read`. It resolves every requested path and rejects anything that does not sit inside `approved_docs/`.
- **Extension Allow-List (enforced by the server):** Anything that is not a `.txt` file is rejected.
- **Least Privilege:** The server has no tool that writes, deletes, or lists files, and no tool that runs commands.
- **Model-Level Refusal (best effort, not a guarantee):** The tool description tells the model the tool only reads from the approved folder, so a capable model will often decline an out-of-scope request before calling the tool. This depends on the model and the prompt, so it is a first filter and not a security boundary. The server-side check above is what actually enforces the restriction, and `test_server.py` demonstrates it with a traversal attempt that bypasses the model entirely.

Walkthrough of both layers: `docs/diagrams/security-refusal-flow.md`.

---

## 🖼️ Screenshots

| Evidence | File |
| :--- | :--- |
| Server startup | `docs/screenshots/01-server-startup.png` |
| `test_server.py` output, including the blocked traversal attempt | `docs/screenshots/02-test-server-output.png` |
| MCP Inspector: tools and a tool call | `docs/screenshots/03a-inspector-tools-and-call.png` |
| MCP Inspector: prompts | `docs/screenshots/03c-inspector-prompts.png` |
| MCP Inspector: tool call result | `docs/screenshots/03d-inspector-tool-call.png` |
| `client.py` discovery output | `docs/screenshots/04-client-discovery.png` |
| Full agent trace | `docs/screenshots/05-agent-trace-full.png` |

---

## 👤 Author

**Sameer Ahmed** — BSAI student at SZABIST Karachi (2023–2027).

- **GitHub:** [SameerAhmedAI](https://github.com/SameerAhmedAI)
- **LinkedIn:** [sameer-ahmed-ai](https://linkedin.com/in/sameer-ahmed-ai)
- **Portfolio:** [sameerahmed.me](https://sameerahmed.me)
- **Email:** [sameerahmedrahi@gmail.com](mailto:sameerahmedrahi@gmail.com)

---