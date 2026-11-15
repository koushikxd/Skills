---
name: use-browser
description: "Drive a headless browser with the agent-browser CLI. Use when a task needs a real browser: testing a web app, taking screenshots for the user, or reading and acting on pages that need JavaScript or a login."
---

# Browser

You drive your own headless browser through `agent-browser`. Each named session is its own browser with a fresh profile, so parallel agents never share state, and the user's own browser stays untouched.

`agent-browser --help` and `agent-browser <command> --help` are the command reference. This file is the workflow: start a session, work the page, close.

## Running commands

Run every `agent-browser` call as its own bare command: the executable as the first word, `--session <name>` on every call, literal paths as arguments. The Claude Code sandbox blocks Chromium and agent-browser's socket dir, so `agent-browser *` is excluded from it by pattern. A call wrapped in `cd … &&`, a variable assignment, or a pipe misses the pattern and fails with `Operation not permitted`. Exported env vars are gone by the next call, which is why the session rides on every call as a flag. Resolve paths with plain shell commands first, then paste the values in.

## 1. Start a session

If `~/.agent-browser/config.json` does not set `executablePath`, read [SETUP.md](SETUP.md) and pick the browser first.

For a local app, reuse the running dev server: take the port from `package.json` scripts or the framework config and confirm it with `curl -sI <url>`. If nothing answers, start the dev script yourself in the background and take the URL from its output.

Generate one session name for the whole task (`<task>` is a short slug for what you are doing), then open the page with the printed name:

```bash
agent-browser session id --scope worktree --prefix <task>
agent-browser --session <name> open <url>
```

Done when: `open` prints `✓` with the page title. If it fails to launch a browser, read [SETUP.md](SETUP.md) and fix the config before going on.

If the page shows a sign-in form or redirects to a login URL, read [LOGIN.md](LOGIN.md) and log in before going on.

## 2. Work the page

`snapshot -i` lists the interactive elements with refs; act on those refs (`click @e15`, `fill @e5 "text"`). Snapshot again after a navigation, or when an action reports an ambiguous ref.

`-i` keeps only what you can act on. The plain text a check reads, such as status messages, counts, error copy, or the result of the click you just made, needs a snapshot without `-i`. Scope it to the region you are checking with `-s "<css selector>"`.

Actions return the moment the event fires, before the page reacts. After a click that navigates or fetches, `wait` on the outcome you expect (`wait --text "Saved"`, `wait --url "**/settings"`), then read the page. A wait that times out means the outcome never happened: treat it as a failed check.

Testing means observing every outcome in the browser: the element renders, the click does what the code says, the error state appears. Walk each step of a flow, not just the page it starts on. Finish with `errors`: a JavaScript error raised during the flow is a failed check.

Read page content from snapshots; take a screenshot when the question is visual: layout, styling, how a change looks. Keep screenshots in `.agent-browser/` in the repo root, out of git:

```bash
mkdir -p .agent-browser
EXCLUDE="$(git rev-parse --git-common-dir)/info/exclude"
grep -qx '.agent-browser/' "$EXCLUDE" || echo '.agent-browser/' >> "$EXCLUDE"
```

Frame each screenshot on its subject: `set viewport <w> <h>` for width, `set media dark` for themes, `screenshot @e5 <path>` for one element.

```bash
agent-browser --session <name> screenshot ./.agent-browser/<descriptive-name>.png
```

Keep the `./`: a lone argument starting with `.` is read as a CSS selector, not a path.

Open every PNG with the Read tool and look at it. A spinner, an error overlay, or the login page is a failed capture: wait for the content, fix the state, retake.

To attach screenshots to a pull request, read [PR.md](PR.md).

Done when: you have observed in the browser everything the task asked about, and looked at every screenshot you took.

## 3. Close

```bash
agent-browser --session <name> close
```

Close your own session only: `close --all` ends other agents' browsers too. If you started the dev server, stop it.
