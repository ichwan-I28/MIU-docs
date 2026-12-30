# MIU online

> **This is new.** It has run on the internet with the real Google sign-in since December 30, 2026, for one person. The Claude app on a Mac and on an iPhone show its memories.

MIU online is MIU as an ordinary website. You sign in with Google, connect Claude once, and your memories work on your computer, in a browser, and on your phone. There is nothing to install.

<img src="images/online.png" width="760" alt="Four phone screens in blue on white: signing in with Google, connecting Claude, the question whether Claude may use your memories, and one memory">

- [For someone who uses it](#for-someone-who-uses-it)
- [Which one do you need?](#which-one-do-you-need)
- [Look at it first](#look-at-it-first)
- [Put it online](#put-it-online)
- [How it keeps people apart](#how-it-keeps-people-apart)
- [What you should know](#what-you-should-know)

## For someone who uses it

1. Open the website and click **Sign in with Google**.
2. Click **Open Claude**. Claude asks if you want to add MIU, and everything is filled in. Click **Add**, then **Connect**.
3. MIU asks if Claude may use your memories. Check that it says `claude.ai`, and click **Allow**.

Then tell Claude: "Interview me for MIU, five short questions."

If the button doesn't work, open **Customize > Connectors > Add custom connector** in Claude, and paste the address that MIU shows under the button. Don't change the other options.

You do this once. After that, Claude on your phone knows your memories too, if you use the same Claude account. **Settings** in MIU shows when Claude was last there.

On Claude's free plan, you can add one custom connector.

## Which one do you need?

| | MIU on your Mac | MIU online |
|---|---|---|
| Setting it up | Terminal and an extension | Sign in with Google |
| Claude on your computer | Yes | Yes |
| Claude on your phone and in a browser | No | Yes |
| Where your memories are | A file on your Mac | With the person who runs the website, at Cloudflare |
| Works without internet | The page does | No |

**Use one of them, not both.** They don't copy changes to each other. With both on, Claude would see two memories that slowly become different. To move, open **Settings** in MIU online, bring your `preferences.json`, and turn off the extension.

## Look at it first

This runs MIU online on your own computer. You need the code, which is private for now.

```sh
cd ~/Desktop/MIU
npm run online -- try
```

Open http://localhost:8787. Instead of Google, you see a page with two people who aren't real. Be one, then sign out and be the other: each has their own memories. Ana runs this one, so in her **Settings** you can also try inviting a friend. Press **Ctrl+C** in Terminal to stop.

It starts empty, so you won't see the memories that Claude already knows. They are safe in your own file. To look at a copy of them here, click **Settings** and bring your `preferences.json`. The copy is gone when you stop.

While it runs, you can also connect Claude Code to it. Open a second Terminal window:

```sh
claude mcp add --transport http miu-try http://localhost:8787/mcp
claude mcp login miu-try
```

To remove it later, run `claude mcp remove miu-try`. The Claude app can't connect to this one, because it only runs on your computer.

## Put it online

One person does this once, for everyone. You need a free [Cloudflare](https://dash.cloudflare.com/sign-up) account and a Google account.

1. Run this. The first time, your browser opens so that you can sign in to Cloudflare. If it asks for a **workers.dev** name, choose a short one that everyone may see. That becomes a part of your address. At the end, you see the address, and then a question. Leave the Terminal window open.

   ```sh
   npm run online
   ```

2. Google has to know your website. Open the [Google Auth Platform](https://console.cloud.google.com/auth/clients), make a project, and click **Get started**. Choose a name and **External**.
3. Click **Create client** and choose **Web application**. Under **Authorized redirect URIs**, add your `workers.dev` address with `/signed-in` after it.
4. Google shows a **Client ID** and a **Client secret**. Terminal asks for one after the other, and tells you when you paste the wrong one. The secret is like a password: give it to nobody, and don't put it in a chat or a screenshot.
5. Terminal asks who may use MIU. Type your own Google address. The first address here runs this MIU and can invite others.
6. Open your address and sign in.

**To invite a friend,** open **Settings** on your website, type your friend's Google address under **Friends**, and click **Invite**. Then send them the address of your website. MIU doesn't send an email. **Remove** ends their access at once. They can still sign in to save a copy of their memories or to delete them.

When there is a newer MIU, your website doesn't change by itself. Run `git pull`, `npm install`, and `npm run online` again. It asks nothing this time, and everyone's memories and connections stay.

Cloudflare's free plan is enough for you and a few friends. When it is used up for the day, MIU stops until the next day. It doesn't send a bill.

## How it keeps people apart

```mermaid
flowchart LR
    A((Ana)) -- "Sign in with Google" --> Worker["MIU online"]
    B((Ben)) -- "Sign in with Google" --> Worker
    Claude["Claude, for Ana"] -- "Ana's key" --> Worker
    Worker <--> AM[("Ana's memories")]
    Worker <--> BM[("Ben's memories")]
```

- **Everyone has their own small database.** Many websites keep everyone in one big table and pick out your rows. Here, the program opens your database and never sees another one while it works for you. On Cloudflare, this is called a **Durable Object**.
- **Google says who you are.** MIU has no passwords, so nobody can steal them from it.
- **Claude gets its own key**, for your memories only. The way apps do this is called **OAuth**: the app sends you to MIU, you say yes there, and MIU gives the app a key that you can take back.
- **Only Claude can ask.** Requests from other apps are refused.
- **Hidden memories** stay hidden from Claude, just like on your Mac.
- **Leaving is easy.** In **Settings**, you can save a copy of your file, disconnect everything, or delete your account.

## What you should know

- **The person who runs the website could technically read what is stored.** Cloudflare encrypts it, but not with a key that only you have. MIU says this on its own page too. Don't save passwords or secrets.
- **Running it for others is a responsibility.** You then keep other people's private information. Many countries have laws about that. Start with yourself and a few friends who know this.
- **Forgetting is not instant.** Cloudflare can restore this kind of storage to any moment in the past 30 days.
- **Nobody outside this project has checked the security yet.** That should happen before strangers use it.
