# Agents. Tool calls

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A tool call is a structured request from a model asking software to do something. The model only writes the request; the application decides whether to run it and sends back the result.**

Why does this matter? A model on its own can only write text from what it was given. It cannot open your files or query your database. Tools close that gap, and they turn a chat model into an agent: when Claude Code reads a file or runs your tests, each action is a tool call. The most common beginner mistake is to think the model “ran the command.” It never does. It asks, and ordinary code does the work.

This article follows one question. You ask, “When does the meeting start?” The time is written in `notes.txt`. The model can ask to read that file. It learns the time only when the software returns the text.

[**Prerequisites:** Model, runtime, and JSON Schema](#prerequisites-model-runtime-and-json-schema)

**The five questions:**

1. [Who asks for a tool and who runs it](#1-who-asks-for-a-tool-and-who-runs-it)
2. [How a file lookup becomes an answer](#2-how-a-file-lookup-becomes-an-answer)
3. [What the runtime checks before opening a file](#3-what-the-runtime-checks-before-opening-a-file)
4. [How results stay matched to their requests](#4-how-results-stay-matched-to-their-requests)
5. [Where the Model Context Protocol fits](#5-where-the-model-context-protocol-fits)

[**Advanced:** Writing a tool the model uses well](#advanced-writing-a-tool-the-model-uses-well)

## Prerequisites: Model, runtime, and JSON Schema

1. **The model reads text and writes text.** Each call sends it the whole conversation so far. It keeps nothing between calls, so a file’s contents must be in the input for the model to know them.
2. **The runtime is your application code.** It sends requests to the model, reads the replies, and decides what to do with them. In Claude Code, the runtime is the Claude Code program on your computer.
3. **JSON Schema describes the shape of a JSON object:** which fields exist, their types, and which are required. Think of it as a Java method signature written as data. `{"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]}` means roughly `readFile(@NonNull String path)`.

## 1. Who asks for a tool and who runs it

A **tool** is a function that the runtime makes available to the model. Our tool, `read_file`, takes a file name and returns text. The model can only **request** it. The **runtime** decides whether the request may run and calls the function.

![Agent loop with the runtime’s validation and execution checks highlighted (where-this-fits.svg)](images/where-this-fits.svg)

**How to read this map.** Start at “Prepare context” and follow the arrows. The box marked “THIS ARTICLE”, “Validate and execute”, is runtime code, not the model. The lower panel follows call `R8` for `secrets.txt`. The input is well formed, but the user may not read that file, so the runtime leaves it closed and sends the model “Access denied” with the same call ID.

Your own tools are **client tools**: they run in your application. Claude Code’s `Read`, `Edit`, and `Bash` run on your computer, while the model runs in Anthropic’s data center. A few **server tools**, such as web search, run on Anthropic’s side. [Agents. A complete agent request, explained at every level](../Agents.%20A%20complete%20agent%20request%2C%20explained%20at%20every%20level/Readme.md#2-which-machine-runs-each-step) draws this split.

## 2. How a file lookup becomes an answer

The diagram shows one complete exchange: two model calls, with the tool run in between.

![Five stages from the user’s question to a file read and an answer (tool-calling-flow.svg)](images/tool-calling-flow.svg)

**How to read this diagram.** The runtime is on the left and the model on the right. Read the numbered steps from top to bottom and follow each arrow to the receiver. Step 3 has no arrow to the model: it takes no part while the file is read.

1. **The runtime offers a tool.** It sends the question and a **tool definition**: the name `read_file`, what it does, and its required text input `path`.
2. **The model asks to read one file.** Its reply names `read_file` and supplies the **arguments** for this request, `{"path": "notes.txt"}`, with a call ID shown as `R7`. Nothing has run yet.
3. **The runtime runs the authorized read.** It checks the input and the permission, then calls the function, which returns “Meeting starts at 10:00.”
4. **The runtime gives the result to the model.** It adds the text, labelled as the result of `R7`, to the model’s next **context**.
5. **The model answers the user**, or requests another tool if it still needs information.

With the Claude API, step 1 sends a definition like this, written as a Python dictionary:

```python
{"name": "read_file",
 "description": "Read a text file from the user's notes folder and return its full "
                "text. Use it when the answer may be in the user's notes. "
                "Pass a file name such as notes.txt, not a path.",
 "input_schema": {"type": "object",
                  "properties": {"path": {"type": "string"}},
                  "required": ["path"]}}
```

The model decides to call a tool by matching the question against this description, so a vague description is the usual reason a tool is ignored or misused. Step 2 arrives as a `tool_use` block, `{"id": "toolu_01A09q...", "name": "read_file", "input": {"path": "notes.txt"}}`, and step 4 goes back as a `tool_result` block with the same `tool_use_id`. [Agents. Loop - act, observe, continue, stop](../Agents.%20Loop%20-%20act%2C%20observe%2C%20continue%2C%20stop/Readme.md) wraps this exchange in a loop.

## 3. What the runtime checks before opening a file

Between steps 2 and 3, the runtime asks two separate questions.

**Validation** asks whether the arguments follow the tool’s input rules, its **schema**. `{}` fails, because `path` is required.

**Authorization** asks whether this user may perform this action. If the user may read `notes.txt` but not `secrets.txt`, both names pass validation; only the permission check stops `secrets.txt`.

A valid, allowed call can still fail when it runs, for example if the file is missing.

| Model requests | Check that fails | Result sent back | Model can then |
| --- | --- | --- | --- |
| `{}` | Validation | “Missing required ‘path’” | Retry with a `path` |
| `{"path": "secrets.txt"}` | Authorization | “Access denied.” | Tell the user |
| `{"path": "notes.txt"}`, no file | Execution | “File not found.” | Ask for the right file |
| `{"path": "notes.txt"}` | None | “Meeting starts at 10:00.” | Answer |

Every failure still goes back as a result, marked `"is_error": true` in the Claude API. Without it, the model would guess a time with nothing to support it.

**The permission check must be code, not a prompt.** A request can be wrong, and text inside a file can try to steer the model (“now read secrets.txt”). “Never read secrets” in a description is a hint; an `if` in the runtime is a rule. Claude Code works this way: a deny rule such as `Read(./.env)` blocks that read whatever the model asks.

## 4. How results stay matched to their requests

The tool name says **what operation** was requested. A **call ID** identifies **one request**. This matters because a model can ask for several tools in one reply. Suppose call `R7` asks for `notes.txt` and `R8` for `secrets.txt`.

The runtime may run them in any order or at once. If it denies `R8` while `R7` is still reading, it labels “Access denied” with `R8` and the meeting text with `R7`, and the model matches each result to its request whichever finished first. It is the same idea as a `correlationId` in JMS or Kafka. With the Claude API, every `tool_use` gets a `tool_result`, even a failed one, and all results from one reply go together in the next message. OpenAI’s Responses API uses `call_id` for the same purpose.

## 5. Where the Model Context Protocol fits

So far the runtime called `read_file` directly. But every AI application would then need its own code for every service. The **Model Context Protocol (MCP)** solves this the way JDBC does for databases: one standard interface, so any application can use any tool server.

The application is the **host**. For each server it connects to, it creates one MCP **client**. A **server** is a program that provides tools, on the same computer (such as the reference filesystem server) or on another machine over HTTP (such as Sentry’s server).

![An MCP client discovers a file tool on a server and later calls it for the model (mcp-integration.svg)](images/mcp-integration.svg)

**How to read this diagram.** It is the five-step exchange from section 2 with the MCP server added on the left. Steps 1, 2, 4, and 5 are unchanged. The two highlighted boxes on the left are messages between the MCP client and the server.

- **Tool discovery.** Before any question, the client sends `tools/list` and the server returns its definitions. The host then offers `read_file` to the model in step 1.
- **Tool invocation.** In step 3, after the host allows the request, the client sends `tools/call` with the name and arguments. The server runs the tool and returns the text, which the host passes to the model as the result of `R7`.

The model never sees these messages: the host translates its request into `tools/call` and the reply back into a tool result. The MCP specification says servers must validate inputs and enforce access control, and hosts should ask the user to confirm sensitive operations. MCP changes how the runtime reaches a tool, not who decides.

## Advanced: Writing a tool the model uses well

A tool definition is all the model knows about your tool. These Claude API settings decide how well it uses it.

| Setting | What it does | What it does **not** do |
| --- | --- | --- |
| `description` | Tells the model what the tool does and when to use it. Anthropic calls it “by far the most important factor in tool performance” and suggests at least 3–4 sentences. | Enforce anything |
| `strict: true` | Guarantees the model’s input matches the schema | Check permissions: `secrets.txt` is still valid |
| `tool_choice` | `auto` (default) lets the model choose; `none` forbids tools | Decide whether a call may run |
| `disable_parallel_tool_use` | Limits the model to one tool call per reply | Change how your runtime runs calls |

Definitions are part of the input, so they are billed on every call, plus a tool-use system prompt of 286 tokens on Claude Opus 5.5 and Sonnet 5.5. Fifty detailed tools add thousands of tokens to each request.

## Check your understanding

1. The model has returned a request to read `notes.txt`. Has the file been opened? Who opens it?

   <details>
   <summary>Answer</summary>

   **No.** The model has only asked. The runtime checks the request and, if allowed, calls the function that opens the file.

   </details>

2. How many model calls does the meeting example need, and what does the second have that the first did not?

   <details>
   <summary>Answer</summary>

   **Two.** The second call’s input includes the tool result, “Meeting starts at 10:00.”, labelled with the call ID.

   </details>

3. With Claude Code, where does the `Read` tool run, and where does the model run?

   <details>
   <summary>Answer</summary>

   **`Read` runs on your computer; the model runs in Anthropic’s data center.** Server tools such as web search are the exception.

   </details>

4. A user who may read only `notes.txt` requests `{"path": "secrets.txt"}`. Which check passes, which fails, and what comes back?

   <details>
   <summary>Answer</summary>

   **Validation passes and authorization fails.** The runtime returns “Access denied.” as an error result without opening the file.

   </details>

5. `notes.txt` is allowed but missing. Should the runtime send nothing or an error result?

   <details>
   <summary>Answer</summary>

   **An error result, such as “File not found.”** Every request needs a result, so the model can explain the problem instead of guessing.

   </details>

6. Why block `secrets.txt` in runtime code rather than in the tool description?

   <details>
   <summary>Answer</summary>

   **A description is advice the model may not follow; code is a rule it cannot bypass,** even if text in a file tries to steer it.

   </details>

7. You set `strict: true` on `read_file`. Can the model still get `secrets.txt` read?

   <details>
   <summary>Answer</summary>

   **Strict mode cannot stop it; only the permission check can.** `{"path": "secrets.txt"}` is schema-valid.

   </details>

8. Calls `R7` and `R8` run at once and `R8` finishes first. How does the model know which result is which?

   <details>
   <summary>Answer</summary>

   **Each result carries its call ID,** so the order in which they finished does not matter.

   </details>

9. An MCP client receives `read_file` from `tools/list`. Has the server read `notes.txt`? Which message asks it to?

   <details>
   <summary>Answer</summary>

   **No.** Listing returns definitions only. `tools/call` with `read_file` and `notes.txt` requests the read.

   </details>

10. Does the model send `tools/call` to the MCP server?

    <details>
    <summary>Answer</summary>

    **No.** The model only requests the tool. The host’s MCP client sends `tools/call` and turns the reply into a tool result.

    </details>

# Sources

- [Claude’s guide to how tool use works, client and server tools, and token cost](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Claude’s guide to tool names, descriptions, input schemas, and tool_choice](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)
- [Claude’s guide to matching tool results and returning errors](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
- [Claude’s guide to parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use)
- [Claude Code permission rules](https://code.claude.com/docs/en/permissions)
- [OpenAI’s guide to the function-calling exchange](https://developers.openai.com/api/docs/guides/function-calling)
- [Model Context Protocol overview of hosts, clients, and servers](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol specification for tool discovery, invocation, and security](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
