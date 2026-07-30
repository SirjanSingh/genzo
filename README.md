# claudegame (Free)

Mini-games in a tray app while your AI assistant thinks — auto-dismisses when it's done.

**This repo is the public home for installs and docs.** Source code is not published yet; it will land here when the free edition is ready to open-source.

**[Download latest release](https://github.com/SirjanSingh/genzo/releases/latest)** — Windows `.exe` · macOS `.dmg`

Inspired by [microtaskrr](https://github.com/whoisyurii/microtaskrr). You never need to press Esc to get back to work: the **Stop** hook closes the game and returns focus to your editor.

---

## Install on Windows

**Requirements:** Windows 10/11 x64, [WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) (pre-installed on most machines).

1. Open **[Releases](https://github.com/SirjanSingh/genzo/releases/latest)**
2. Download **`claudegame_*_x64-setup.exe`**
3. Run the installer — claudegame appears in the **system tray**
4. Tray → **Start at login** (recommended; hooks do nothing if the app isn't running)
5. Wire up [Cursor](#cursor) or [Claude Code](#claude-code) (see below)

**Test:** Tray → **Play a game now**

```powershell
$u = "http://127.0.0.1:47913/event"
irm $u -Method Post -ContentType "application/json" -Body '{"session_id":"test","hook_event_name":"UserPromptSubmit"}'
Start-Sleep -Seconds 3
irm $u -Method Post -ContentType "application/json" -Body '{"session_id":"test","hook_event_name":"Stop"}'
```

---

## Install on macOS

**Requirements:** macOS 11+, Node.js on PATH (for Cursor hooks).

1. Open **[Releases](https://github.com/SirjanSingh/genzo/releases/latest)**
2. Download the `.dmg` for your Mac:
   - **Apple Silicon:** `*_aarch64.dmg`
   - **Intel:** `*_x64.dmg`
3. Drag **claudegame** into **Applications** — lives in the **menu bar** (no Dock icon)
4. Menu bar → **Start at login**
5. Same hook setup as Windows

**Gatekeeper (unsigned):** Right-click → **Open** the first time, or:

```bash
xattr -cr /Applications/claudegame.app
```

**Test:** Menu bar → **Play a game now**

---

## Cursor

Claude Code hooks in `~/.claude/settings.json` do **not** fire from Cursor's agent. Use the hook script from the latest release:

1. Download **`cursor-hook.js`** from [Releases](https://github.com/SirjanSingh/genzo/releases/latest)
2. Save it to `~/.cursor/hooks/claudegame.js` (create the folder if needed)
3. Create or edit `~/.cursor/hooks.json`:

**Windows** (replace `YOUR_USER`):

```json
{
  "version": 1,
  "hooks": {
    "beforeSubmitPrompt": [{ "command": "node \"C:\\Users\\YOUR_USER\\.cursor\\hooks\\claudegame.js\" UserPromptSubmit" }],
    "preCompact":       [{ "command": "node \"C:\\Users\\YOUR_USER\\.cursor\\hooks\\claudegame.js\" PreCompact" }],
    "stop":             [{ "command": "node \"C:\\Users\\YOUR_USER\\.cursor\\hooks\\claudegame.js\" Stop" }]
  }
}
```

**macOS / Linux** (replace `YOUR_USER`):

```json
{
  "version": 1,
  "hooks": {
    "beforeSubmitPrompt": [{ "command": "node \"/Users/YOUR_USER/.cursor/hooks/claudegame.js\" UserPromptSubmit" }],
    "preCompact":       [{ "command": "node \"/Users/YOUR_USER/.cursor/hooks/claudegame.js\" PreCompact" }],
    "stop":             [{ "command": "node \"/Users/YOUR_USER/.cursor/hooks/claudegame.js\" Stop" }]
  }
}
```

Restart Cursor. The tray app must be running. Requires **Node.js** on PATH.

---

## Claude Code

1. Launch claudegame (tray / menu bar icon visible)
2. **Enable Claude Code hooks** from the tray menu
3. Use Claude Code in a terminal — a game appears on each prompt

Hooks merge into `~/.claude/settings.json` with a backup at `~/.claude/settings.json.claudegame-backup`.

Manual wiring:

```jsonc
{
  "hooks": {
    "UserPromptSubmit": [{ "hooks": [{ "type": "http", "url": "http://127.0.0.1:47913/event", "timeout": 2 }] }],
    "PreCompact":       [{ "hooks": [{ "type": "http", "url": "http://127.0.0.1:47913/event", "timeout": 2 }] }],
    "Stop":             [{ "hooks": [{ "type": "http", "url": "http://127.0.0.1:47913/event", "timeout": 2 }] }]
  }
}
```

---

## Free games

Four mini-games, chosen at random (never the same twice in a row):

| Game | What you do | Scored on |
|------|-------------|-----------|
| **Snake** | Steer with arrows / WASD | Apples per minute |
| **Typing** | Type the words | Words per minute |
| **Aim** | Click the targets | Targets per minute |
| **Reaction** | Wait for green, then click | Best reaction time (ms) |

Switch games anytime with the **tab bar** or **Tab** / **Shift+Tab**.

Tray → **Show stats** for local bests, sparklines, and recent runs. Everything stays on your machine.

---

## Tray menu

- **Play a game now**
- **Show stats**
- **Pause** — 15 min / 1 hour / until resume
- **Enable / Disable Claude Code hooks**
- **Start at login**
- **Open stats file**

---

## Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `CLAUDEGAME_PORT` | `47913` | Hook server port (must match hook URLs) |

---

## Source code

**Not published yet.** This repo currently ships **installers, docs, and the Cursor hook script** only. The free-edition source will be added here when development stabilizes.

---

## License

MIT — see [LICENSE](LICENSE).
