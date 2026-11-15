# Pick the browser

The browser choice lives once per machine, in `~/.agent-browser/config.json`. Take the first Chromium-family app installed:

```bash
for app in "Helium" "Google Chrome" "Brave Browser" "Microsoft Edge" "Chromium"; do
  exe="/Applications/$app.app/Contents/MacOS/$app"
  [ -x "$exe" ] && echo "$exe" && break
done
```

Write its path into the config with your file-writing tool (the sandbox blocks shell writes to `~/.agent-browser`), keeping any keys already there:

```json
{ "executablePath": "<path printed above>" }
```

agent-browser drives Chromium over CDP, so stock Firefox and Safari do not work. With no Chromium-family app installed, ask the user to run `agent-browser install` (downloads Chrome for Testing) and skip the config.

Done when: the config sets `executablePath`, or the user has run `agent-browser install`.
