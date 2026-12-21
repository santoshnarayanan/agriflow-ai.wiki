# MCP server

_Last updated 21 December 2026, describing the Phase 11 change._

This page explains what MCP is, why AGRIFLOW-AI has an MCP server, and how it works, one step at a time. It is written for someone new to the topic.

## 1. What MCP is

MCP stands for **Model Context Protocol**. It is an open standard, published by Anthropic, for connecting an AI application to outside tools and data. Think of it as a plug: any app that speaks MCP can use any server that speaks MCP.

MCP has three parts:

| Part | Who runs it | What it does |
|---|---|---|
| **Client** | The AI app, such as Claude Desktop | Connects to servers, lists what they offer, and lets Claude call their tools |
| **Server** | A small program we write | Offers tools (actions to read data) to any client that connects |
| **Protocol** | Both sides | The shared message format they use to talk |

## 2. Why AGRIFLOW-AI has one

Without MCP, each AI app needs its own custom connection to our data. With MCP, we write the server once, and any MCP client can use it.

For this project, the purpose is simple: **let Claude Desktop answer questions about your farms from the real data**, such as "which fields are on Green Valley?" or "what did the batch say about Plot A?", without copying the data by hand.

It is also a learning step. CCA exam topics cover tool design, and MCP is how tools are shared with other apps.

## 3. How a question flows

1. You ask Claude Desktop a question about a farm.
2. Claude Desktop, the client, sees that the `agriflow` server offers a matching tool.
3. Claude Desktop starts the server as a child process and sends the tool call over standard input.
4. The server runs the tool, which reads the database through the same services the app uses.
5. The result comes back to Claude Desktop, and Claude writes the answer.

The server opens no network port. It runs only while Claude Desktop uses it.

## 4. What the server offers

| Tool | What it returns |
|---|---|
| `list_farms` | Every farm, with its id, name and region |
| `list_fields(farm_id)` | The fields on one farm |
| `get_field(field_id)` | One field, with its crops and their sowing and harvest dates |
| `get_batch_answer(field_id)` | The newest saved nightly-batch recommendation for the field, with a `stale` flag. Returns nothing if none has been saved. |

Each tool is **read-only**. None of them changes data, and none calls Claude, so using them costs nothing.

The `stale` flag is true when the field changed after the batch was sent, so the answer may no longer match the field.

## 5. Check it works (without Claude Desktop)

From the project folder:

```bash
source .venv/bin/activate
python -m agriflow.mcp_server
```

The server then waits for a client. It prints nothing until a client connects, so this step only proves it starts without errors. Stop it with Ctrl+C.

## 6. Connect Claude Desktop

Add this to Claude Desktop's configuration file, replacing the two paths with the project's location on your Mac:

```json
{
  "mcpServers": {
    "agriflow": {
      "command": "/path/to/agriflow-ai/.venv/bin/python",
      "args": ["-m", "agriflow.mcp_server"],
      "cwd": "/path/to/agriflow-ai"
    }
  }
}
```

The `cwd` line matters: the server reads its database address from the `.env` file in the project folder. Restart Claude Desktop after saving. The server should appear in its tools list.

## 7. What it sends out

Whatever a tool returns goes to the client, and in Claude Desktop's case, to Claude. That means field names, areas, crops and saved recommendations. The server never returns the API key or the contents of `.env`. Share only what you are happy to share.

## Status

Checked so far: the server starts over standard input and output, answers the connection handshake, lists its four tools as read-only, and returns live data from the database.

Not yet done: connecting it to Claude Desktop, and running the MCP inspector (a tool that lets you test a server without an AI app).

## Related

- [Features and screens](Features): the screens that show the same data
- [Nightly batch](Nightly-batch): where the saved batch answers come from
