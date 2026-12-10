# 🚀 MCP-Agent-Playground - LangChain Agent for MCP Tool Discovery

**MCP-Agent-Playground** is a hands-on exploration of the **Model Context Protocol (MCP)** for AI agents. A **LangChain agent** connects to an **MCP server**, discovers the tools it exposes at runtime, and calls them to answer user questions, all over the **2026-07-28 MCP specification**. File access is locked to an approved folder and enforced at two independent layers.

---

## 🏗️ System Architecture & Workflow

The project is a single-server, single-agent setup. The agent holds no hardcoded tool list: it asks the MCP server what it offers, picks the right tool for each question, and returns the result.

1. **Input:** The user asks the LangChain agent a question in plain language.
2. **Discovery:** The agent connects through an MCP client (MCPAdapter / FastMCP) and discovers the server's tools at runtime.
3. **Processing:** An OpenRouter-hosted free model decides which tool to call and with what arguments. The FastMCP server executes it.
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
    Agent -.->|Out-of-scope request: refuses without calling a tool| User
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

The third question shows the agent refusing a path-traversal attempt purely through reasoning, without calling the tool. This is a second, independent layer of security on top of the server-side check shown in the output of `test_server.py` (`docs/screenshots/`).

---

## 🛠️ Technology Stack

### MCP Server
- **Protocol:** Model Context Protocol (MCP), 2026-07-28 specification
- **Server Framework:** FastMCP, exposing tools, a resource template, and a prompt
- **Language:** Python

### Agent
- **Agent Framework:** LangChain
- **MCP Client:** MCPAdapter / FastMCP client for runtime tool discovery
- **LLM Provider:** OpenRouter, using `:free` models (tested with `qwen/qwen3.8-27b:free`)

### Scripts
- **`test_server.py`:** No-LLM server check
- **`client.py`:** Plain MCP client for discovery, tool calls, resources, and prompts
- **`agent.py`:** LangChain agent that calls MCP tools through OpenRouter

---

## 📂 Project Directory Structure

```
MCP-Agent-Playground/
├── server.py              # MCP server (FastMCP)
├── test_server.py         # Quick server check (no LLM)
├── client.py              # Plain MCP client: discovery, tool calls, resources, prompts
├── agent.py               # LangChain agent using MCP tools via OpenRouter
├── approved_docs/         # The only files the server may read
│   ├── welcome.txt
│   └── policy.txt
├── docs/
│   ├── MCP_Manual.docx    # Full MCP technical manual (Part B deliverable)
│   ├── diagrams/          # Architecture + workflow diagrams (.mmd + .png)
│   └── screenshots/       # Terminal and MCP Inspector run evidence
├── requirements.txt
├── .env.example           # Template for environment variables
└── .gitignore
```

`docs/MCP_Manual.docx` is the full MCP technical manual. It covers architecture, primitives, communication flow, security, MCP vs traditional APIs, MCP + AI agents, MCP + LangChain, and this proof of concept. `docs/diagrams/` holds the architecture, agent-tool flow, and security-refusal flow diagrams, each with a `.mmd` source file and a rendered `.png`.

---

## 🚀 Installation & Local Setup

### Prerequisites
- **Python** (3.8 or higher)
- **OpenRouter API Key** (free, no credit card required): [openrouter.ai/keys](https://openrouter.ai/keys)
- **OpenRouter free model ID:** a current `:free` model from [openrouter.ai/models](https://openrouter.ai/models) (filter by "free")

### Step 1: Clone the Repository
```bash
git clone https://github.com/SameerAhmedAI/MCP-Agent-Playground.git
cd MCP-Agent-Playground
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
2. Open `.env` and fill in your details:
   ```env
   OPENROUTER_API_KEY="YOUR-OPENROUTER-API-KEY"
   LLM_MODEL="YOUR-OPENROUTER-FREE-MODEL-ID"
   MCP_SERVER_URL="KEEP-THE-DEFAULT-FROM-.ENV.EXAMPLE"
   ```
   - **OpenRouter API Key:** Your key from [openrouter.ai/keys](https://openrouter.ai/keys).
   - **LLM Model:** A current `:free` model ID. This project was tested with `qwen/qwen3.8-27b:free`.
   - **MCP Server URL:** Leave as the default unless you change the server's host/port.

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

This project exposes MCP primitives rather than HTTP endpoints. All of them are discoverable at runtime through the MCP client.

| Primitive | Name | Access Level | Description |
| :--- | :--- | :--- | :--- |
| **Tool** | `add` | Unrestricted | Adds two numbers |
| **Tool** | `multiply` | Unrestricted | Multiplies two numbers |
| **Tool** | `read_approved_file` | `approved_docs/` only, `.txt` only | Reads a text file from the approved documents folder |
| **Resource Template** | `docs://approved/{name}` | Approved documents | Exposes approved documents as MCP resources |
| **Prompt** | `summarize_note` | Unrestricted | Prompt template for summarizing a note |

---

## 🔒 Security Best Practices Implemented

- **Path Confinement:** `read_approved_file` resolves every path against `approved_docs/` and rejects anything outside it.
- **Extension Allow-List:** Files with a non-`.txt` extension are rejected.
- **Tool-Level Denial:** The server blocks a direct traversal attempt itself (see `docs/screenshots/02-test-server-output.png`).
- **Agent-Level Refusal:** The agent independently declines out-of-scope file requests before calling any tool (see the example trace above and `docs/diagrams/03-security-refusal-flow.mmd`).

---


## 👤 Author

**Sameer Ahmed** — BSAI student at SZABIST Karachi (2023–2027).

- **GitHub:** [SameerAhmedAI](https://github.com/SameerAhmedAI)
- **LinkedIn:** [sameer-ahmed-ai](https://linkedin.com/in/sameer-ahmed-ai)
- **Portfolio:** [sameerahmed.me](https://sameerahmed.me)
- **Email:** [sameerahmedrahi@gmail.com](mailto:sameerahmedrahi@gmail.com)

---