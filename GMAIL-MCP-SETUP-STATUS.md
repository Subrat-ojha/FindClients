# Gmail MCP Setup — Status & Resume Handoff

**Saved:** 26 Nov 2026
**Status:** ✅ Setup complete and verified. ⚠️ One step left: restart OpenCode so the Gmail MCP server loads the saved token.

---

## TL;DR — what to do when you come back

1. **Fully quit and reopen OpenCode.**
2. Reopen this session.
3. Say **"back"** (or just ask me to verify Gmail).
4. I'll run: read labels → search inbox → create a **draft** (never auto-send).
5. Done — full read/write Gmail access in-session.

That's it. Nothing else needs configuring.

---

## What was completed

| Step | Result |
|---|---|
| New Google Cloud project | `gmail-mcp-personal` — ID `graphite-flare-515918-n7` |
| Gmail API | Enabled for that project |
| OAuth consent screen | External / Testing, app name `Gmail MCP`, support email `iamsubratojha@gmail.com` |
| Scopes | `https://www.googleapis.com/auth/gmail.modify` + `https://www.googleapis.com/auth/gmail.settings.basic` |
| Test user | `iamsubratojha@gmail.com` (added under Audience) |
| OAuth client | **Desktop app**, named `gmail-mcp-desktop` |
| Key installed | `%USERPROFILE%\.gmail-mcp\gcp-oauth.keys.json` (top-level `installed`, project `graphite-flare-515918-n7`) |
| Login / consent | Completed in Brave; redirected to `http://localhost:3000/oauth2callback` → "Authentication successful" |
| Token saved | `%USERPROFILE%\.gmail-mcp\credentials.json` — has `refresh_token`, correct scopes |
| Live API test | ✅ `users.getProfile` → `iamsubratojha@gmail.com`; `users.labels.list` → 15 labels |

**`resumexpert.ai` and all pre-existing Google Cloud projects were NOT touched.**

---

## Files on disk (only these changed locally)

```
C:\Users\asus\.gmail-mcp\
├── credentials.json                      ← NEW: OAuth token (access + refresh), 610 bytes
├── gcp-oauth.keys.json                   ← REPLACED: new Desktop client for gmail-mcp-personal
└── gcp-oauth.keys.resumexpert.bak.json   ← BACKUP of the old Web client key (do not delete yet)
```

Downloaded original (can delete once confident):
```
C:\Users\asus\Downloads\client_secret_643459570511-norubrbeshbh70d6uv99gqon4ckmmmgv.apps.googleusercontent.com.json
```

Config left unchanged:
```
C:\Users\asus\.config\opencode\opencode.json
  mcp.servers.gmail = { type: "local", command: ["npx", "@gongrzhe/server-gmail-autoauth-mcp"] }
```

---

## Why the restart is needed

The server (`@gongrzhe/server-gmail-autoauth-mcp`) calls `loadCredentials()` **once at startup**. The process OpenCode launched had started *before* login existed, so it had no token. That process was recycled (PID 192 killed) → OpenCode detached the Gmail tools for this session and does not auto-respawn a killed MCP server.

Current live state: **no** `server-gmail-autoauth-mcp` node process running.

After restart, OpenCode spawns it fresh → it reads `credentials.json` → tools come online.

---

## Skills installed (global)

Location: `C:\Users\asus\.agents\skills\`

- `cold-email` — from `coreyhaines31/marketingskills` (Snyk: Med Risk)
- `research` — from `mattpocock/skills` (Snyk: Low Risk)

Install command used:
```
npx skills add coreyhaines31/marketingskills@cold-email -g -y
npx skills add mattpocock/skills@research -g -y
```

---

## Browse (Chrome control) setup

- Installed via official installer script (`%TEMP%\opencode\opencode-browse-install.ps1`), already run.
- Connected to **Brave** (`brave-this-computer`), relay v0.1.5, pairingState connected.
- All Cloud Console tabs opened during setup were closed. Group label used: `gmail-setup`.

---

## Troubleshooting when resuming

**Tools still say "No access, refresh token…"**
→ OpenCode didn't reload the server. Fully quit (not just reload window) and relaunch.

**Need to re-auth (e.g. token revoked, or "Testing" mode 7-day refresh-token expiry)**
```powershell
npx @gongrzhe/server-gmail-autoauth-mcp auth
```
It prints a URL, listens on port 3000, callback `http://localhost:3000/oauth2callback`.
- Port 3000 must be free.
- Sign in as `iamsubratojha@gmail.com` (the test user).
- Expect "Google hasn't verified this app" → Advanced → Continue (it's your own app).
- Tick both permission checkboxes → Continue → "Authentication successful".
- Then restart OpenCode again.

**Refresh token expiring:** app is in **Testing** publishing status, so refresh tokens expire after ~7 days. If that becomes annoying, either re-run auth weekly or publish the app (only test users exist, so publishing is low risk but not required).

**Rollback to the old resumexpert key**
```powershell
Copy-Item "$env:USERPROFILE\.gmail-mcp\gcp-oauth.keys.resumexpert.bak.json" `
          "$env:USERPROFILE\.gmail-mcp\gcp-oauth.keys.json" -Force
Remove-Item "$env:USERPROFILE\.gmail-mcp\credentials.json" -Force
```
(That key is a Web client and will NOT work with this server — rollback only restores prior state, it does not give working Gmail access.)

**Delete the whole experiment**
1. Google Cloud Console → project `gmail-mcp-personal` → Settings → Shut down (delete) project.
2. Delete `C:\Users\asus\.gmail-mcp\` entirely.
3. Remove the `gmail` entry from `opencode.json` if desired.
4. Revoke app access at https://myaccount.google.com/permissions

---

## Security notes

- `credentials.json` and `gcp-oauth.keys.json` are secrets — never commit, never paste into chat.
- Scopes granted are broad: read/compose/send/modify mail + manage settings/filters.
- Standing rule for future sessions: **always confirm before sending email**; drafts by default.
- App is unverified/Testing — only `iamsubratojha@gmail.com` can authorize it.

---

## Session details

- OpenCode session ID: `ses_de71a0caaffea0JJTiN9fJkigh`
- MCP server source (for reference):
  `C:\Users\asus\AppData\Local\npm-cache\_npx\952459504b2da320\node_modules\@gongrzhe\server-gmail-autoauth-mcp\dist\index.js`
