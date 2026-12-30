# Changing MIU yourself

You don't need to understand all the code to change it. Start with one small change, see it work, and go on from there.

## Prepare

You need [Node.js](https://nodejs.org) 22.18 or newer, Google Chrome for the tests, and a copy of the MIU repository, which is private for now. Check your version with `node --version`. Then:

```sh
cd ~/Desktop/MIU
npm install
npm test
```

At the end you should see `fail 0`. If so, everything works on your Mac, and any new failure comes from your change.

## Your first change

Let's make the interview shorter: three questions, not five.

1. Open `packages/claude/src/index.ts` and find `GET_TO_KNOW_ME`.
2. Change `five short questions` to `three short questions`. That text is what Claude reads. You just changed what an AI does by editing a sentence.
3. Check that nothing broke:

   ```sh
   npm run check
   npm test
   ```

4. Try it for real:

   ```sh
   npm run extension
   ```

   Click **Install**, quit Claude with **Cmd+Q**, open it again, and choose **Get to know me** under **+** in a new chat.
5. Keep it, or go back:

   ```sh
   git commit -am "Ask three questions"   # keep it
   git restore .                          # or throw away every change since the last commit
   ```

A second one to try: change `--blue:#0052ff` in `apps/web/src/style.css` to another colour and run `npm start`.

## Commands

| Command | What it does |
|---|---|
| `npm start` | Builds the page and opens it in Chrome |
| `npm run extension` | Builds the extension and opens it in Claude |
| `npm run claude-code` | Builds the extension and connects it to Claude Code |
| `npm run update` | Gets the newest version from GitHub, then does the same as `npm run extension` |
| `npm run check` | Looks for mistakes in the types. Takes a few seconds |
| `npm test` | Builds everything and runs all tests |
| `npm run build` | Only builds |
| `npm run online -- try` | Runs [MIU online](miu-online.md) on your own computer |

To run one test file, build first, then for example: `node --test apps/web/test/page.test.ts`.

## Where to look

| To change | Open |
|---|---|
| What Claude can do, and the texts it reads | `packages/claude/src/index.ts` |
| The card in the chat | `packages/claude/card/` |
| The page | `apps/web/src/` |
| MIU online | `apps/online/src/` |
| The file format | `packages/core/src/format.ts` |
| Searching | `packages/core/src/search.ts` |
| Saving | `packages/core/src/store.ts` |
| The font | `packages/font/src/index.ts` |

## Rules that keep memories safe

- Every change to the file from the extension goes through `Store.change`. Writing to the file any other way can lose memories.
- Everything Claude receives goes through `visible` first. This includes the card, because Claude can read what the card gets.
- Never commit your real `preferences.json`. Git is set to ignore it.
- When you fix a bug, first write a test that fails because of it. Then you know that the fix works, and that the bug can't come back unnoticed.

## Work on it with Claude

`CLAUDE.md` holds the rules of this project, and Claude Code reads it by itself. Say what you want and how you will know that it works:

> On the page, pressing N should start a new memory, but not while I'm typing. Add a test, and write it in the journal.

Then read what it changed with `git diff` before you commit. Ask it to explain any line you don't understand. That is one of the best ways to learn.

## Release a new version

1. Choose the number, and set it everywhere at once:

   ```sh
   npm version 0.7.3 --workspaces --include-workspace-root --no-git-tag-version
   ```

   Raise the last number for fixes and small additions, and the middle one for something clearly new. Below 1.0, a project is early and still changing. There is no hurry to get there.

2. Add an entry at the top of `journal.md`: what was built, what was tested, and what was not.
3. Run `npm run check` and `npm test`.
4. Commit and push. GitHub then runs all tests on Linux and keeps the built files for download, under **Actions**.
5. To test on a Mac or on Windows at GitHub too, choose **Actions > Check > Run workflow**. Those minutes count more, ten times on a Mac and twice on Windows, so it doesn't run by itself.

## Ideas for later

- **MIU for other people, without installing anything.** They would add MIU to Claude with a link and sign in. MIU would then be a server on the internet that keeps other people's memories, so it needs accounts, hosting, and a serious look at security first.
- **Search by meaning for large memories.** Today that works up to 50.
