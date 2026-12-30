# MIU online

> **This is new and not in use yet.** It passes its tests on a computer, but it has not run on the internet or with the real Claude phone app. This guide explains the idea and the steps for later.

The normal MIU keeps your memories in a file on your Mac. That is the most private way, but your phone can't reach that file. MIU online is a second home for the same memories: a small server that belongs to you.

## Which one do you need?

| | MIU on your Mac | MIU online |
|---|---|---|
| Claude on your Mac | Yes | Yes |
| Claude on your phone and in a browser | No | Yes |
| Where your memories are | A file on your Mac | Your own Cloudflare account |
| Who protects them | Your Mac's login | Your MIU password, and Cloudflare |
| Works without internet | The page does | No |
| Cost | Free | Free, within Cloudflare's free plan |

**Use one of them, not both.** They don't copy changes to each other. With both on, Claude would see two memories that slowly become different.

## Look at it first

This runs MIU online on your own computer. Nothing leaves it.

```sh
cd ~/Desktop/MIU
npm run online -- try
```

Open the address it shows, and use the password it shows. Press **Ctrl+C** in Terminal to stop.

It starts empty, so you won't see the memories that Claude already knows. They are safe in your own file. To look at a copy of them here, click **Settings** and bring your `preferences.json`. The copy is gone when you stop.

<img src="images/online.png" width="760" alt="Four phone screens in blue on white: signing in, one memory, the question whether Claude may use your memories, and the settings">

While it runs, you can also connect Claude Code to it. Open a second Terminal window:

```sh
claude mcp add --transport http miu-try http://localhost:8787/mcp
claude mcp login miu-try
```

Your browser asks for the password, and then Claude Code is connected. To remove it later, run `claude mcp remove miu-try`. The Claude app can't connect to this one, because it only runs on your computer.

## Put it online

You need a free [Cloudflare](https://dash.cloudflare.com/sign-up) account.

1. Run this. The first time, your browser opens so that you can sign in to Cloudflare.

   ```sh
   npm run online
   ```

2. Choose a password with at least 12 characters, one that you use nowhere else. A password manager can make one. Until you choose it, MIU lets nobody in.
3. Open the address that ends in `workers.dev`, and sign in.
4. Click **Settings**, and bring your `preferences.json`.
5. In Claude, open **Customize > Connectors > Add custom connector**, and enter the address that Settings shows. It ends in `/mcp`.
6. A page asks if Claude may use your memories. Check that it says `claude.ai`, and type your password.
7. Turn off the MIU extension on your Mac, so that Claude has only one memory.

On Claude's free plan, you can add one custom connector.

## How it stays yours

- **Your password** is the only way in. After 5 wrong tries, everyone has to wait, longer each time. Someone who keeps guessing can make you wait too, but they can't get in that way, and you stay signed in where you already are.
- **Claude gets its own key**, never your password. The way apps do this is called **OAuth**: the app sends you to MIU, you say yes there, and MIU gives the app a key that you can take back.
- **Only Claude can ask.** Requests from other apps are refused.
- **Hidden memories** stay hidden from Claude, just like on your Mac.
- **Leaving is easy.** In Settings, save a copy of your file at any time. **Disconnect everything** signs you out everywhere and ends Claude's access. To change your password, run `npm run online -- password`.

What you should know before you choose it:

- Your memories are then on Cloudflare's computers. Cloudflare encrypts them when it stores them, but MIU itself doesn't add a lock that only you can open.
- Forgetting is not instant there. Cloudflare can restore this kind of storage to any moment in the past 30 days, so a forgotten memory may still exist in that history for a while.
- Nobody outside this project has checked the security yet. Don't put anything in it that would hurt you if others read it.

## How it works

```mermaid
flowchart LR
    Phone["Claude on your phone"] <--> Anthropic["Claude's servers"]
    Anthropic <-- "MCP, with a key" --> Worker["MIU online<br/>apps/online"]
    You((You)) <-- "password" --> Worker
    Worker <--> Owner[("Your memories<br/>one Durable Object")]
```

- A **Worker** is a small program that Cloudflare runs when a request arrives.
- A **Durable Object** is a place that belongs to one thing, here one person. Only one copy of it runs, so two changes can never cross each other.
- What Claude can do, the card, and the page come from the same code as on your Mac.
