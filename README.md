# Pied ACP

Pied's [Agent Client Protocol](https://agentclientprotocol.com/overview/introduction) adapter for the [`pi`](https://github.com/earendil-works/pi) coding agent.

`pied-acp` communicates ACP JSON-RPC 2.0 over stdio to an ACP client such as Zed and spawns `pi --mode rpc`, bridging requests and events between the two.

## Status

This is an MVP-style adapter intended to be useful today and easy to iterate on. Some ACP features may be not implemented or are not supported (see [Limitations](#limitations)). Development is centered around [Zed](https://zed.dev) editor support, other clients may have varying levels of compatibility.

Expect some minor breaking changes.

## Features

- Streams assistant output as ACP `agent_message_chunk`
- Maps pi tool execution to ACP `tool_call` / `tool_call_update`
  - Tool call locations are surfaced when available for ACP clients that support opening the referenced file/context
  - Relative file paths from pi are resolved against the session cwd before being emitted as ACP tool locations, which enables follow-along features in clients like Zed
  - For `edit`, `pied-acp` attempts to infer a 1-based line number from a unique `oldText` match in the pre-edit file snapshot and includes it in the emitted tool location when possible
  - For `edit`, `pied-acp` snapshots the file before the tool runs and emits an ACP **structured diff** (`oldText`/`newText`) on completion when possible
- Session persistence
  - pi stores its own sessions in `~/.pi/agent/sessions/...`
  - `pied-acp` stores a small mapping file at `~/.pi/pied-acp/session-map.json` so `session/load` can reattach to a previous pi session file
- Slash commands
  - Loads file-based slash commands compatible with pi’s conventions
  - Adds a small set of built-in commands for headless/editor usage
  - Supports skill commands (if enabled in pi settings, they appear as `/skill:skill-name` in the ACP client)
- Skills are loaded by pi directly and are available in ACP sessions
- (Zed) `pied-acp` emits “startup info” block into the session (pi version, context, skills, prompts, extensions - similar to `pi` in the terminal). You can disable it by setting `quietStartup: true` in pi settings (`~/.pi/agent/settings.json` or `<project>/.pi/settings.json`). When `quietStartup` is enabled, `pied-acp` will still emit a 'New version available' message if the installed pi version is outdated.
- (Zed) Session history is supported in Zed starting with [`v0.225.0`](https://zed.dev/releases/preview/0.225.0). Session loading / history maps to pi's session files. Sessions can be resumed both in `pi` and in the ACP client.

## Prerequisites

Make sure pi is installed

```bash
npm install -g @earendil-works/pi-coding-agent
```

- Node.js 22+
- `pi` installed and available on your `PATH` (the adapter runs the `pi` executable)
- Configure `pi` separately for your model providers/API keys

## Install

### Add Pied ACP to [Zed](https://zed.dev/docs/agents/external-agents/)

Use `npx` so each new ACP process resolves the published package:

- Node.js 22+
- `pi` on your `PATH`
- Pi configured for your model providers and API keys

```json
{
  "agent_servers": {
    "pied": {
      "type": "custom",
      "command": "npx",
      "args": ["--yes", "@digital-overground/pied-acp@latest"],
      "env": {}
    }
  }
}
```

#### Global install

```bash
npm install -g @digital-overground/pied-acp
```

```json
{
  "agent_servers": {
    "pied": {
      "type": "custom",
      "command": "pied-acp",
      "args": [],
      "env": {}
    }
  }
}
```

You can also run the registry/npm-published adapter with `npx`; verify the source if you need this fork's release stream specifically:

```json
{
  "agent_servers": {
    "pied": {
      "type": "custom",
      "command": "node",
      "args": ["/path/to/pied-acp/dist/index.js"],
      "env": {}
    }
  }
}
```

## Features

- `PI_ACP_ENABLE_EMBEDDED_CONTEXT=true` advertises ACP `promptCapabilities.embeddedContext` support to the client.
- Default: unset/any other value means `false`.
- When disabled, compliant ACP clients should avoid sending embedded `resource` blocks. If they send them anyway, `pied-acp` still degrades gracefully by converting them into plain-text prompt context.

## Configuration

Environment variables:

- `PI_ACP_ENABLE_EMBEDDED_CONTEXT=true` advertises ACP embedded resource support.
- `PI_ACP_DISABLE_UPDATE_CHECK=true` disables startup update checks.
- `PI_ACP_RELEASE_REPO=owner/repo` checks a different GitHub release repository.
- `PI_ACP_PI_COMMAND=/path/to/pi` runs a specific Pi executable.

Example:

```json
{
  "agent_servers": {
    "pied": {
      "type": "custom",
      "command": "node",
      "args": ["/path/to/pied-acp/dist/index.js"],
      "env": {
        "PI_ACP_ENABLE_EMBEDDED_CONTEXT": "true"
      }
    }
  }
}
```

## Slash Commands

`pied-acp` supports slash commands:

- `/compact [instructions...]` - run Pi compaction with optional custom instructions
- `/autocompact on|off|toggle` - toggle automatic compaction
- `/export` - export the current session to HTML in the session cwd
- `/session` - show session stats
- `/name <name>` - set the session display name
- `/queue all|one-at-a-time` - set Pi queue mode
- `/changelog` - print the installed Pi changelog
- `/steering` - get or set Pi steering mode
- `/follow-up` - get or set Pi follow-up mode
- `/model` - map to the client model selector
- `/thinking` - map to the client thinking selector

Skill commands can be enabled in Pi settings and appear as `/skill:skill-name` in compatible ACP clients.

## Releases and Updates

Pied ACP uses its own semantic version stream. The package version lives in [package.json](./package.json), and release tags must match it as `pied-vMAJOR.MINOR.PATCH`.

Publishing a tag such as `pied-v1.0.0` runs the GitHub release workflow, builds and tests the adapter, packs `pi-acp.tgz`, and uploads it to [GitHub Releases](https://github.com/digital-overground/pied-acp/releases).

At startup, the adapter checks [digital-overground/pied-acp releases](https://github.com/digital-overground/pied-acp/releases) and the upstream Pi npm package. Set `PI_ACP_DISABLE_UPDATE_CHECK=true` to disable those notices.

## Upstream

This repository remains a GitHub fork of [svkozak/pi-acp](https://github.com/svkozak/pi-acp), so upstream changes can be fetched and merged over time.

- Skill commands can be enabled in pi settings and will appear in the slash command list in ACP client as `/skill:skill-name`.

**Note**: Slash commands provided by pi extensions are not currently supported.

## Authentication

This agent supports **Terminal Auth** for ACP clients that implement it.
In Zed, this will show an **Authenticate** banner that launches pi in a terminal.
Launch pi in a terminal for interactive login/setup:

```bash
pied-acp --terminal-login
```

Your ACP client can also invoke this automatically based on the agent's advertised `authMethods`.

## Development

```sh
npm install
npm run dev
npm run build
npm run lint
npm test
```

Project layout:

- `src/acp/*` - ACP server and translation layer
- `src/pi-rpc/*` - Pi subprocess wrapper and RPC protocol bridge
- `src/pi-extension/*` - bundled Pi extension helpers used by the adapter

## Releases

All changes enter `main` through pull requests and must pass the required `quality` check. Use Conventional Commit titles and squash merges:

- `fix:` creates a patch release
- `feat:` creates a minor release
- `feat!:` or a `BREAKING CHANGE:` footer creates a major release

After changes merge, Release Please opens or updates a release pull request containing the version bump and changelog. Merging that pull request creates the version tag and GitHub Release, reruns the package quality checks, and publishes `@digital-overground/pied-acp` to npm through trusted publishing.

## Limitations

- No ACP filesystem delegation (`fs/*`) and no ACP terminal delegation (`terminal/*`). pi reads/writes and executes locally.
- MCP servers are accepted in ACP params and stored in session state, but not wired through to pi in this adapter. If you use [pi MCP adapter](https://github.com/nicobailon/pi-mcp-adapter) it will be available in the ACP client.
- Assistant streaming is currently sent as `agent_message_chunk` (no separate thought stream).
- Queue is implemented client-side and should work like pi's `one-at-a-time`
- ACP session history can be resumed in pi directly with `/resume`.

## License

MIT. See [LICENSE](./LICENSE).
