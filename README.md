# Maths MCP Server

A lightweight **Model Context Protocol (MCP)** arithmetic server built with **FastMCP** (`fastmcp>=4.0.5`).

Supports **both `stdio` (local subprocess)** and **SSE (`0.0.0.0:$PORT`)** transports so it can run locally via `uv` / `fastmcp` or be deployed remotely (e.g., on Render) for cloud-hosted LangGraph agents.

---

## 🛠️ Available MCP Tools

| Tool | Signature | Description |
|---|---|---|
| `add` | `add(a: float, b: float) -> float` | Returns `a + b`. |
| `subtract` | `subtract(a: float, b: float) -> float` | Returns `a - b`. |
| `multiply` | `multiply(a: float, b: float) -> float` | Returns `a * b`. |
| `divide` | `divide(a: float, b: float) -> float` | Returns `a / b` (raises `ValueError` on `b == 0`). |
| `modulus` | `modulus(a: float, b: float) -> float` | Returns `a % b` (raises `ValueError` on `b == 0`). |

---

## 🔄 Transport Modes

| Mode | When Used | How It Connects |
|---|---|---|
| `stdio` (default) | Local development (`PORT` and `MCP_TRANSPORT` unset) | Spawned as a subprocess via `uv` / `fastmcp run` |
| `sse` | Cloud hosting (`PORT` set or `MCP_TRANSPORT=sse`) | Served over HTTP SSE at `http://0.0.0.0:$PORT/sse` |

---

## ⚙️ Local Setup & Running

### 1. Install Dependencies
```bash
uv sync
```

### 2. Run Locally (`stdio` mode)
```bash
uv run --with fastmcp fastmcp run src/maths_mcp_server/main.py
```

### 3. Run Locally (`sse` mode)
```bash
MCP_TRANSPORT=sse PORT=8081 uv run python src/maths_mcp_server/main.py
```

The SSE endpoint is served at `http://localhost:8081/sse`.

---

## ☁️ Render Deployment Notes

- **Start Command:** `uv run python src/maths_mcp_server/main.py` (or `python src/maths_mcp_server/main.py`)
- Render automatically injects `PORT`, which activates `transport="sse"` on `0.0.0.0:$PORT`.
- Connect your LangGraph / Streamlit client by setting:
  ```env
  MATH_MCP_URL=https://<your-render-service>.onrender.com/sse
  ```
