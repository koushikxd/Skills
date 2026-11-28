---
name: view-tweet
description: Read X/Twitter posts and research topics on X. Reading returns exact text, full thread, replies, metrics, quoted post and media via the fxtwitter API. Research finds posts with the Grok CLI's web search, then confirms each one through fxtwitter. Use when the user shares an x.com or twitter.com post link, or asks what X or tech Twitter is saying about a topic.
---

# View Tweet

Your own fetch tools cannot read X: x.com answers with a 402 or a login wall. Two routes can:

- **fxtwitter API**: free, instant, exact. X's own data as JSON: the author's thread verbatim, replies, metrics, quoted post, media URLs. Its search endpoint is down (503), so it cannot find posts on a topic.
- **Grok CLI**: `web_search` finds posts on a topic, and `WebFetch` reads a rendered x.com page. Spends the user's Grok subscription usage, takes 20s or more, and its output is a model transcription: treat every post it names as a **lead** until fxtwitter confirms it.

fxtwitter is the source of truth. Pick the branch:

- **A link**: steps 1 to 3, then use the posts and replies as context for what the user asked.
- **A topic** ("what is X saying about…", "research … on Twitter"): the research steps at the end.

## 1. Thread

Take the status id from the link (the digits after `/status/`; `twitter.com` and `?s=` query strings are fine):

```bash
curl -s https://api.fxtwitter.com/2/thread/<id> | jq '{code, thread: [.thread[]? | {id, url, author: .author.screen_name, created_at, text, likes, reposts, replies, views, quote: (.quote | if . then "@\(.author.screen_name): \(.text)" else null end), media: [.media.all[]? | "\(.type) \(.url)"]}]}'
```

Runs fine inside the sandbox. Branch on the result:

- **`thread` has posts**: go to step 2. A standalone post is a thread of one. The posts are in order, and each `text` is verbatim. A reply link also returns the posts it replies to.
- **`code` 200 with an empty `thread`**: find the root with the conversation endpoint (step 2's command, for this id). Its `thread` array runs from the root down to this post; rerun step 1 with `thread[0].id`.
- **`code` 404**: the post is deleted, private, or the link is wrong. Tell the user which link failed. The post's content comes only from a successful read, never from memory or the URL slug.
- **Any other failure** (no JSON, 5xx, timeout): read the post with grok (step 3).

To see an image, download its media URL to `$TMPDIR` and view the file.

## 2. Replies

Replies are part of every read. For each post in the thread, fetch its replies; the calls are free, so run them in parallel:

```bash
curl -s "https://api.fxtwitter.com/2/conversation/<id>" | jq '{code, replies: [.replies[]? | {url, author: .author.screen_name, created_at, text, likes, replies}]}'
```

- One page holds about 25 replies, ranked by likes, each `text` verbatim. Append `?ranking_mode=recency` for the newest instead.
- The author's own next thread post shows up as a reply; skip any reply whose `url` is already in the thread.
- Report the replies that carry substance (pushback, corrections, answers, links), with handle, likes, and verbatim text.

## 3. grok's full read (fxtwitter down)

Only when step 1 failed outright:

```bash
grok -p "$(cat <<'EOF'
Read this X post with WebFetch: <URL>

Return, in this order:
- Author: display name and @handle
- Date
- Text: the exact post text, verbatim. If it is a thread by the same author, every post in order, each verbatim, numbered.
- Quoted post: author and verbatim text, if any
- Media: one line per image or video describing it, if any
- Links: expanded URLs in the post
- Replies: up to 5 notable replies, handle plus verbatim text, if the page shows them

Quote, never paraphrase. If the page does not contain the post, reply exactly: NOT FOUND, followed by what the page showed.
EOF
)" --effort low --tools WebFetch --allow WebFetch 2>&1
```

Long posts can arrive cut at "Show more". Tell the user the text came from Grok's transcription, not from X's data.

## Research a topic

**R1. Search with grok.** Set the window: the one the user named, else the last 30 days (say which in the answer).

```bash
grok -p "$(cat <<'EOF'
Use web search to research what people on X are saying about: <TOPIC>
Window: <FROM> to <TO> (YYYY-MM-DD).

Run several searches: different phrasings, the accounts central to the topic, and the strongest disagreements. Then return up to 20 posts that best represent the discussion, one per line, nothing else:
<x.com status URL> | @handle | YYYY-MM-DD | one-sentence gist

List only posts your searches returned. If they found nothing relevant, reply exactly: NO RESULTS.
EOF
)" --effort medium --tools web_search --allow WebSearch --disallowed-tools search_tool,use_tool --max-turns 15 > /tmp/grok-research.txt 2>&1
```

For a broad topic, split it into 2 or 3 angles and run one call per angle in parallel, each to its own `/tmp/grok-*.txt`. Each call spends Grok usage, so ask before running more than three.

**R2. Confirm every lead.** For each status URL, in parallel:

```bash
curl -s https://api.fxtwitter.com/2/status/<id> | jq '{code, url: .status.url, author: .status.author.screen_name, created_at: .status.created_at, text: .status.text, likes: .status.likes, reposts: .status.reposts, replies: .status.replies, views: .status.views}'
```

Keep a lead only when fxtwitter returns it and the author matches Grok's line. Drop the rest, and count them.

**R3. Read the posts the answer rests on.** For the handful the synthesis leans on, run steps 1 and 2: the full thread and its replies often hold the real argument.

**R4. Answer** from the confirmed posts only: quote fxtwitter's text with handle, date, likes, and URL. Grok's gists are triage notes; the synthesis is yours, built from the verbatim texts. State the window and how many leads failed confirmation.

## Running grok

- **Run it outside the sandbox.** Claude Code parent: set `dangerouslyDisableSandbox: true` on the first attempt. Grok writes session files under `~/.grok/sessions`, so a sandboxed run dies at startup with `Couldn't create session: Permission denied ... FS_PERMISSION_DENIED`.
- **Every flag in the commands is load-bearing.** A misconfigured run burns usage and returns nothing: one cost $0.67 over 32 turns.
  - `--tools` pins grok to the one tool the job needs. Unpinned, grok goes hunting for skills and shells out, headless mode cancels those calls, and the run ends with nothing. Use exactly `web_search` and `WebFetch`; grok 1.0.92 rejects `XSearch` and `x_search`.
  - `--allow` pre-approves that tool. Without it a headless run cannot ask, and stderr says `permission required: web_search was not run`. grok also reads `~/.claude/settings.json` permission rules, so a tool allowed there works without the flag; keep the flag anyway.
  - `--disallowed-tools search_tool,use_tool` removes the MCP meta-tools that `--tools` keeps, which otherwise let grok wander through every MCP server it finds.
  - `--max-turns` caps the spend.
- **Read stderr.** `--tools "<name>" names no tool, so other tools stay available` means the pin failed and grok ran unpinned: discard that output and tell the user which name grok rejected.
- **Write grok's output under `/tmp`.** `$TMPDIR` resolves to a different folder outside the sandbox, so a file grok writes there is not where a sandboxed read looks.
- `--effort low` suffices for a read (transcription); research uses `medium` so grok plans several searches.
- On an auth error, ask the user to run `! grok login`. On `You've reached your free Grok Build usage limit`, or any quota error, tell the user grok is unavailable until their usage resets or they upgrade, and continue with what fxtwitter can do.
- Several grok calls: run them in parallel with `&`, each redirected to its own `/tmp/grok-*.txt`, then `wait` and read the files.
