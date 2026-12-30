# How MIU works

This page is for you if you have never built something for an AI before. It explains the ideas first, then shows where each one lives in the code.

## The problem

Claude is a language model: it reads text and writes text. By itself, it can't open a file on your Mac. So even if you keep a perfect list of your preferences, Claude doesn't know it is there.

Something has to stand between them, open the file, and hand over the right lines. That is what MIU does.

## The idea: MCP

**Model Context Protocol** (MCP) is an open standard for connecting AI apps to other programs. A protocol is only an agreement about how to talk. USB is a good comparison: any mouse fits any computer because both follow the same agreement.

MCP has three roles. The [official overview](https://modelcontextprotocol.io/docs/learn/architecture) describes them like this:

| Role | What it is | In MIU |
|---|---|---|
| **Host** | The AI app | The Claude app |
| **Client** | The part of the host that keeps one connection to one server | Built into the Claude app |
| **Server** | A program that offers something to the AI | MIU's extension |

"Server" sounds like a big computer far away. Here it is a small program on your own Mac, started by the Claude app.

A server can offer three kinds of things. MIU uses all three:

| Kind | Meaning | In MIU |
|---|---|---|
| **Tool** | Something Claude can do | Find, add, change, or show memories |
| **Resource** | Something the app can read | The page inside the memory card |
| **Prompt** | A ready-made message for you to send | Get to know me, Bring what Claude knows, Tidy my memories |

## What happens when you ask something

You write: *Suggest a dinner. Check MIU first.*

```mermaid
sequenceDiagram
    actor You
    participant Claude as Claude (the model)
    participant App as Claude app (the host)
    participant MIU as MIU extension (the server)
    participant File as preferences.json

    You->>Claude: Suggest a dinner. Check MIU first.
    Claude->>App: Use find_preferences with "food"
    App->>MIU: tools/call
    MIU->>File: Read
    File-->>MIU: All memories
    Note over MIU: Drop the hidden ones,<br/>then search
    MIU-->>App: Loves spicy food, nothing too sweet
    App-->>Claude: The result, as text
    Claude-->>You: How about a spicy noodle soup?
```

Two things are worth noticing:

- **Claude decides, MIU does.** Claude never touches the file. It asks for a tool by name, and MIU does the work and can refuse.
- **Claude chooses by reading descriptions.** Each tool has a short text that says what it does and when to use it. If that text is vague, Claude picks the wrong tool. This really happened: one description said "leave empty to see everything", and it drew Claude away from the card.

The message that travels between the app and MIU is plain text in a format called JSON. This is the one for the question above, shortened a little:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": { "name": "find_preferences", "arguments": { "query": "food" } }
}
```

And this is what MIU answers, shortened:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{ "type": "text", "text": "[{ \"topic\": \"food\", \"text\": \"Loves spicy food, nothing too sweet\" }]" }]
  }
}
```

The app and MIU pass these messages through the program's standard input and output, the same way text goes in and out of a command in Terminal. Nothing goes over the internet at this step.

## Your memory is one file

```json
{
  "preferences": [
    {
      "id": "3f9a1c20",
      "topic": "food",
      "text": "Loves spicy food, nothing too sweet",
      "updated": "2026-12-30T01:00:00.000Z",
      "source": "Claude"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | A short random name, so Claude can say exactly which memory it means |
| `topic` | One or two words, such as food |
| `text` | The memory itself, in one sentence |
| `updated` | When it last changed |
| `source` | `Claude` if Claude wrote it. Missing if you did |
| `private` | `true` if it is hidden from Claude. Missing otherwise |

A plain file is a choice. You can open it, copy it, move it, or delete it without MIU. That is what "a memory you own" means here.

## The parts of the code

```mermaid
flowchart LR
    Claude["Claude app"] <--> Server["Extension<br/>apps/claude-extension/src"]
    Server --- Tools["What Claude can do<br/>packages/claude"]
    Claude <--> Card["Card in the chat<br/>packages/claude/card"]
    Server <--> Core["Core<br/>packages/core"]
    Core <--> File[("preferences.json")]
    File <--> Page["Page in Chrome<br/>apps/web"]
    Page <--> You((You))
    Card <--> You
```

- **Core** knows the file: its format, how to search it, and how to save it safely. Everything else builds on it.
- **Extension** is the MCP server that runs on your computer. What Claude can do with it is written in `packages/claude`, which turns core into tools.
- **Card** is a small web page shown inside the chat. It runs in a sealed frame: it can't read your files or open other pages. When you click **Forget**, the card asks the Claude app, the app asks the extension, and the extension changes the file.
- **Page** is a normal web page. It talks to the file directly through Chrome, after you give it permission. It doesn't need Claude.

This is a **monorepo**: several small programs in one repository, sharing the same core. A fix in core fixes all of them.

## Four problems MIU had to solve

**Two programs saving at once.** Claude can start MIU more than once. In a test, six copies saved 150 memories at the same moment, and 103 were lost, because each copy wrote over the others. Now a copy must take a lock before it saves, like one key for one room. See `Store.change` in `packages/core/src/store.ts`. The page can't see that lock, so just before it saves, it checks whether the file changed. If it did, the page starts again from the newest version.

**A crash in the middle of saving.** MIU never writes directly into your file. It writes a new file next to it, then swaps the two. You have either the old version or the new one, never half of one.

**Really hiding a memory.** Hidden memories are removed before anything else happens, in one function called `visible` in `packages/claude/src/index.ts`. Asking for a hidden memory gives exactly the same answer as asking for one that doesn't exist, so even its existence stays secret.

**Searching by meaning.** MIU's search matches words, so "spicy" doesn't find "chili". And a search for "food" doesn't find "Allergic to peanuts", which matters even more. But Claude understands meaning. So with 50 memories or fewer, MIU gives Claude the matches first and then all the others, without the hidden ones, and lets it judge. With more than 50, Claude gets only the matches.

## Words you will meet

| Word | Meaning |
|---|---|
| **Repository** | The project folder with its whole history, kept by Git and copied to GitHub |
| **Commit** | One saved step in that history, with a message |
| **TypeScript** | JavaScript that also checks what kind of value goes where, and finds mistakes before you run it |
| **Node.js** | The program that runs JavaScript outside a browser |
| **npm** | Downloads the libraries a project uses, and runs its commands |
| **Build** | Turning the source code into the files people use: `MIU.mcpb` and `MIU.html` |
| **`.mcpb`** | A package with an MCP server inside, which the Claude app can install |
| **Test** | Code that uses your code and complains when the result is wrong |

Next: [change MIU yourself](changing-miu.md).
