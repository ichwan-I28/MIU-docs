# Using MIU

MIU has two parts. The **extension** lets Claude use your memories. The **page** lets you see and change them yourself. Both use the same file, `preferences.json`.

- [Install it](#install-it)
- [Fill it](#fill-it)
- [Use it in a chat](#use-it-in-a-chat)
- [Make Claude check MIU every time](#make-claude-check-miu-every-time)
- [Use the page](#use-the-page)
- [Edit the file yourself](#edit-the-file-yourself)
- [Use it in Claude Code](#use-it-in-claude-code)
- [Update it](#update-it)
- [When something doesn't work](#when-something-doesnt-work)
- [What stays private](#what-stays-private)

## Install it

You need a Mac with the Claude desktop app, [Node.js](https://nodejs.org) 22.18 or newer, Google Chrome for the page, and a copy of the MIU repository, which is private for now. In these guides, that copy is in `~/Desktop/MIU`.

1. In Terminal, go to the MIU folder and prepare it. You do this once.

   ```sh
   cd ~/Desktop/MIU
   npm install
   ```

2. Build the extension and open it in Claude.

   ```sh
   npm run extension
   ```

3. In Claude, click **Install**. For **MIU folder**, choose the folder where `preferences.json` should live.
4. Check that the switch on MIU's page says **Enabled**. Claude can leave it off after installing.

`preferences.json` appears in the folder as soon as MIU runs. That is your memory. It starts empty.

## Fill it

You can write memories yourself, but talking is faster. In a new chat, try one of these:

> Interview me for MIU, five short questions.

> Look at what you already know about me, and show me what you would save in MIU.

> Remember in MIU: I like short answers with an example.

Later, when you have a minute, let it grow by one:

> Ask me one thing that MIU doesn't know yet.

Claude is told to save only what you agree to. Three of these are also ready-made prompts: **Get to know me**, **Bring what Claude knows**, and **Ask me one thing**. In the Claude app, look for them under **+** in the chat.

Good memories are short, last a long time, and say one thing each. "I like short answers with an example" is better than "Today I want a short answer".

## Use it in a chat

You don't have to do anything special. When a question depends on your taste or habits, Claude can look in MIU by itself. If it doesn't, say so:

> Check MIU first, then suggest something for dinner.

To see your memories, write:

> Show my MIU memories.

<img src="images/card.png" width="480" alt="The memory card: one sentence in blue on white, a row of dots, and two buttons, Forget and Hide from Claude">

- Each **dot** is one memory. Click a dot to see it. The newest one opens first, and the card holds up to 30.
- **Click the sentence** to fix it. **Enter** saves, **Esc** cancels. (Needs 0.7.2.)
- ← and → move between memories, after you click a dot.
- **Forget** deletes the memory. It asks once more before it does, because the card can't undo it.
- **Hide from Claude** keeps the memory for you alone. To show it to Claude again, use the page.

To change something, just say it: *Change my food memory to: I love noodles.* If you change your mind in the same chat, say *undo that*.

Memories get old. Now and then, choose **Tidy my memories** under **+**, or write:

> Tidy my MIU memories. Show me what you would change, and I'll pick.

Claude looks for repeats, contradictions, and things that may no longer be true. It can't see the hidden ones, so check those on the page.

## Make Claude check MIU every time

Claude decides by itself when to look in MIU, so it can forget. You can turn it into a rule for all your chats:

1. In Claude, click your initials in the lower left, then **Settings > Your Claude**. (In the older layout, this is **Settings > Account**.)
2. Under **Instructions**, add this:

   > Before you answer anything that depends on my taste, habits, or style, check MIU with find_preferences. Do it even when I don't mention MIU.

Anthropic explains this setting in [Use Claude's personalization features](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features). For Claude Code, put the same sentence in `~/.claude/CLAUDE.md`.

## Use the page

```sh
npm start
```

This opens the page in Chrome. Click **Open my memories** and choose your `preferences.json`. Next time, one click opens the same file.

<img src="images/page.png" width="640" alt="The MIU page: one memory in large blue text, a row of dots, and the buttons Forget and New">

| To do this | Do this |
|---|---|
| Move between memories | Click a dot, or press ← and → |
| Find one, when you have 10 or more | Type in **Find** at the top. **Esc** shows all again |
| Change a memory | Click the sentence and type. It saves by itself |
| Change its topic | Click the topic under the sentence and type |
| Add one | Click **New** |
| Delete one | Click **Forget**. You have a few seconds to **Undo** |
| Hide it from Claude, or show it again | Click **Hide from Claude**. A hidden memory has a hollow dot |
| Open another file | Click **Connected** |

When Claude saves something while the page is open, it appears within about two seconds.

In Safari, the page can only open a copy. Your changes don't reach the file until you click **Copy my changes** and paste them into `preferences.json`.

## Edit the file yourself

The file is yours, so you can open `preferences.json` in any text editor. A new memory needs only a topic and a text. MIU fills in the rest:

```json
{
  "preferences": [
    { "topic": "food", "text": "I love noodles" },
    { "topic": "answers", "text": "Keep it short" }
  ]
}
```

Watch the comma between two memories, and that there is none after the last one. If you make a typo, MIU stops and changes nothing until you fix it. It often tells you which line to look at.

Anything else you write in the file stays there. `preferences.json` may also be a link to a file in a synced folder; MIU then changes the real file and keeps the link.

## Use it in Claude Code

Claude Code is Claude in the Terminal or in an editor such as VS Code. It can use the same memories:

```sh
npm run claude-code
```

This works for every project on your computer. Claude Code doesn't show the card, so ask it to list your memories instead. If your memories are not in `Desktop/MIU`, name the folder:

```sh
MIU_FOLDER=~/Documents/MIU npm run claude-code
```

To disconnect it, run `claude mcp remove miu -s user`.

## Update it

```sh
cd ~/Desktop/MIU
npm run update
```

This gets the newest version, builds it, and opens it in Claude. (Before 0.7.1, run `git pull`, `npm install`, and `npm run extension` instead.) Click **Install** in Claude, then quit Claude completely with **Cmd+Q** and open it again. Your memories are in your own folder, not inside the extension, so an update doesn't touch them.

To check which version is running, ask in a new chat: *Which MIU version is this?* Versions before 0.7 can't answer that; then look at MIU's page in Claude's extension settings.

## When something doesn't work

**There is no `preferences.json`.**
MIU isn't running. Check that the extension is installed and its switch says **Enabled**.

**Claude shows a list, but no card.**
First ask which version is running; the card needs 0.5 or newer. Then check where you are: the card appears in the Claude desktop app. In a chat in Chrome it did not appear when we tried it.

**Claude still uses an old version after an update.**
Quit Claude with **Cmd+Q**; closing the window is not enough. If the old version is still there, uninstall MIU in Claude's extension settings and install it again.

**Claude doesn't look in MIU.**
Claude decides by itself when to look, and it can miss a moment. Write "check MIU" in your message, or [make it a rule](#make-claude-check-miu-every-time). If Claude says it has no such tool, start a new chat.

**`MIU.mcpb` opens in another app, such as VS Code.**
Run `npm run extension`, or drag the file onto **Settings > Extensions** in Claude.

**`npm install` says "6 vulnerabilities".**
You can go on. At the time of version 0.7.2, all of them were in the tool that packs `MIU.mcpb`, which runs only while building, and none were in MIU itself. To check that yourself, run `npm audit --omit=dev`. It should say `found 0 vulnerabilities`.

**`zsh: permission denied: /Users/you/Desktop/MIU`**
The command started with the folder's name. Put `cd` in front of it: `cd ~/Desktop/MIU`.

**"`preferences.json` can't be read."**
Someone edited the file by hand and broke its format, often by losing a comma or a quote. MIU stops so that it doesn't overwrite anything. Repair the file in a text editor, or put back an older copy.

**"MIU is busy with another change."**
Two copies of MIU wanted to save at the same moment. Try again.

## What stays private

- This is about MIU on your Mac. [MIU online](miu-online.md) is different.
- Your memories stay in one file on your Mac. MIU has no server and no account. By itself it sends nothing anywhere and downloads nothing; even its font is built in. If your folder syncs, for example with iCloud, the file syncs too.
- What Claude looks up in MIU becomes part of the chat, like anything you type.
- Claude can't find, change, or delete a hidden memory through MIU, and isn't told that it exists.
- Hidden is not encrypted. Anyone, or any app, that can open the file can read all of it. Don't save passwords or secrets.
- Removing MIU from Claude doesn't delete your memories. To delete them, delete `preferences.json`.
