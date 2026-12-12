# ClaudeCodeBrowser (owner's fork) - LATEST

Fork of nanogenomic/ClaudeCodeBrowser: Claude Code drives Firefox through an extension + local server.

## Changes
- 2026-12-11 ~11:55 PM EST: forked to carrier3rd/ClaudeCodeBrowser, cloned to C:\Users\carri\tools\ClaudeCodeBrowser.
  Security review: my grep pass plus an independent Fable read. Nothing malicious (no outside network calls, no
  obfuscation, no remote code, installer only copies files + one registry key). Weaknesses found and fixed in 09ecfb3:
  page scripts could click the approval banner (now real clicks only); manifest auto-updated from the author's
  releases (removed); "human" approval mode had an agent-token fallback (removed); native host logged everything at
  DEBUG (now INFO); screenshots went to C:\tmp (now ~\.claudecodebrowser\screenshots).
- 2026-12-12 12:01 AM EST: installed. scripts\install.ps1 -> %USERPROFILE%\.claudecodebrowser, registry key
  HKCU\Software\Mozilla\NativeMessagingHosts\claudecodebrowser. ~\.claudecodebrowser\safety.json: read_only true,
  allow_script_execution false, protected_approval human. Registered with Claude Code at user scope
  (`claude mcp add --scope user claudecodebrowser`, shows Connected). Firefox profile "claude-automation" created.

- 2026-12-12 12:41 AM EST: extension ID changed to claudecodebrowser@carrier3rd (install.ps1 rerun so the helper
  accepts it). web-ext 10.10.0 installed globally (npm). Signed by Mozilla as unlisted with the owner's AMO key (user
  env vars AMO_JWT_ISSUER / AMO_JWT_SECRET, read at sign time, never printed): dist\claudecodebrowser-1.4.0-signed.xpi
  (not committed). Installs permanently. To ship a change: bump version in manifest.json, rerun web-ext sign.
- 2026-12-12 12:50 AM EST: signed .xpi installed in the claude-automation profile; end-to-end test passed
  (browser_get_tabs via the server returned its tabs; read-only refusal works). The author's public AMO 1.0.0
  (claudecodebrowser@ligandal.com), installed at 11:54 PM into the owner's normal profile before the review, removed
  by the owner. Sessions started before the MCP add don't have the tools; new ones do.

## Not fixed (by design / known)
- With scripts allowed, one script call can read any logged-in site: keep scripts off and use the separate profile.
- Protected-site check uses the last-seen URL, not the tab acted on. Read tools return password field values.
- server.py keeps running after sessions (ports 8765/8766); end the python process if wanted.

## Use
- Start Firefox with the separate profile: `firefox.exe -P claude-automation -no-remote`. The signed .xpi is installed
  there once (drag it onto the window); no reload needed.
- To let it click/type: set read_only false in safety.json. Scripts: allow_script_execution true (riskier).

## Uninstall
- `claude mcp remove --scope user claudecodebrowser`; delete %USERPROFILE%\.claudecodebrowser; delete the registry key above.
