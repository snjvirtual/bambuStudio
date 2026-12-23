# AI connector (MCP)

BambuStudio Mod can let AI assistants use it while it is running. They work with the
plate you see and the printer the app is connected to, including a printer
reached through your account.

## Turn it on

**Help > AI Connector (MCP)**, then Yes. The box shows a private address like
`http://127.0.0.1:13641/mcp/TOKEN`. It stays on until you turn it off there.
Turning it off makes a new token next time.

## Connect

- **Claude Code:** `claude mcp add --transport http bambu-studio ADDRESS`
- **Claude Desktop** (`claude_desktop_config.json`, needs Node.js):
  `{"mcpServers": {"bambu-studio": {"command": "npx", "args": ["-y", "mcp-remote", "ADDRESS"]}}}`
- **Gemini CLI** (`~/.gemini/settings.json`): `{"mcpServers": {"bambu-studio": {"httpUrl": "ADDRESS"}}}`
- **Antigravity** (`~/.gemini/config/mcp_config.json`): `{"mcpServers": {"bambu-studio": {"serverUrl": "ADDRESS"}}}`
- **Local models:** `slicer-mcp chat --url ADDRESS --base-url http://MODEL-SERVER/v1`
  (from `sNorca/tools/slicer-mcp`)

### Claude on the web or phone

claude.ai cannot reach your computer directly. Run a tunnel, for example
`cloudflared tunnel --url http://127.0.0.1:13641`, then add a custom connector
(Settings > Connectors) with `https://THE-TUNNEL-HOST/mcp/TOKEN` and no sign-in.

This puts the connector on the internet. Anyone who gets that address can read
and change your plate and pause a print. Keep it private, and stop the tunnel
when you are done.

## Tools

Plate: `app_status`, `add_models`, `arrange`, `orient`, `list_presets`,
`select_preset`, `slice`, `open_print_window`.

Printer: `printer_status`, `pause_print`, `resume_print`, `cancel_print`,
`camera_snapshot`.

Starting, resuming and cancelling a print show a question in the app. No answer
within two minutes counts as no. A new file is sent through the app's own print
window, where you press Print.

## Limits

- Pick the printer in the Device tab first.
- Over your account, Bambu's authorization control may refuse commands from a
  self-built app. Check `printer_status` after a command.
- The camera works for A1 and P1 printers on the same network. X1, H2 and P2
  cameras are not supported yet.
