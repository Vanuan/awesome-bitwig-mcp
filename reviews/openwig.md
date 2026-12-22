# openwig

> Review date: 2026-12-22. Source-level review of the repository README and documented bridge/API surface; not installed or executed.

- Repository: <https://github.com/Axyom/openwig>
- Language: Java Patchbay mod + embedded MCP server
- License: GPL-3.0
- Platform: Windows x64 + Bitwig 6.1.7 only at review time; Patchbay 0.36.0-dev.17 + Framework settings mod
- Transport: embedded MCP Streamable HTTP at `http://127.0.0.1:7779/mcp` with bearer token; separate JSON-RPC on `7778`
- Positioning: deep project/mod access through the Patchbay mod API; plugin state, Grid patching, Drum Machine pads, Sampler, automation, routing, export/render, save/open
- Signals: early alpha; ~51 stars at review time; GPL-3.0 is a significant licensing constraint for reuse

## Architecture

`openwig` is a Patchbay mod that runs inside Bitwig and embeds an HTTP MCP server. Authentication uses a bearer token stored under `%LOCALAPPDATA%\BML\mods\openwig\auth\token.txt`, with Host/Origin checks. A JSON-RPC endpoint on port `7778` provides companion access.

The MCP surface is deliberately thin: a few dispatcher tools expose a very large bridge-method catalog. The reviewed live check (2026-11-26) reported 145 of 146 methods executed, with `debug.atom_invoke` not executed and VST2 not exercised.

## MCP tools

Always-available tools:

- `bitwig_methods`
- `bitwig_call` — dispatches any of the 146 bridge methods
- `bitwig_project`
- `bitwig_transport`

Optional, off-by-default mod tools:

- `mod_docs`
- `mod_write_file`
- `mod_read_file`
- `mod_build`
- `mod_install`

## Bridge-method capabilities

The 146-method bridge covers, per the README/live check:

- Plugin state, VST3/CLAP insertion, and VST2 paths (VST2 not exercised in the live check).
- Grid: add/move/connect/rename/delete modules.
- Layers, bands, Drum Machine pads, and Sampler.
- Convolution impulse, sidechains, and modulators.
- Notes, audio events, launcher clips, and automation.
- Routing, DAWproject export/import, offline render, and save/open/clear/delete.
- Each edit is one undo step.

## Safety and verification behavior

- Bearer-token-authenticated local HTTP; Host/Origin checks.
- The token can edit, save, and render; treat it as a privileged local secret.
- The optional mod tools write/build/install code inside Bitwig and are off by default; they are a separate opt-in risk.
- One undo step per edit is documented; no read-back verification contract is described.

## Limits and caveats

- Windows x64 + Bitwig 6.1.7 only; early alpha; GPL-3.0.
- `openwig==0.1.3` is the last old Python SDK; the current project is Patchbay/JVM-based.
- The 146-method catalog is a single dispatcher API rather than a stable named MCP tool surface; clients must discover method names through `bitwig_methods`.
- Mod tools allow code execution inside the Bitwig process; do not enable them for untrusted prompts.

## Relevance to a shared Bitwig MCP profile

`openwig` is a reference for deep Grid/device/pad/routing/modulator access that other projects cannot reach through the public Controller API. Its dispatcher shape is the opposite of a portable core: it is an implementation-specific deep-access extension. Its method list is a useful audit of what a "full project access" tier could contain, but the GPL-3.0 license and narrow platform support argue against using it as a shared core implementation.

## Sources

- Repository and README: <https://github.com/Axyom/openwig>
