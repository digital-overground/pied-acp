# Pied ACP

Pied ACP is Digital Overground's public fork and release stream for `pi-acp`, an [Agent Client Protocol](https://agentclientprotocol.com/overview/introduction) adapter for the [`pi`](https://github.com/earendil-works/pi) coding agent.

The package and executable remain named `pi-acp` for upstream compatibility. The adapter speaks ACP JSON-RPC 2.0 over stdio to clients such as Pied IDE or Zed, starts `pi --mode rpc`, and bridges messages, tool calls, permissions, sessions, and commands between the two.

## Install

Install the Pi coding agent first:

```sh
npm install -g @earendil-works/pi-coding-agent
```

Requirements:

- Node.js 22+
- `pi` on your `PATH`
- Pi configured for your model providers and API keys

Install the latest Pied ACP release:

```sh
npm install -g https://github.com/digital-overground/pied-acp/releases/latest/download/pi-acp.tgz
```

Add the adapter to Pied IDE or Zed:

```json
{
  "agent_servers": {
    "pi": {
      "type": "custom",
      "command": "pi-acp",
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
    "pi": {
      "type": "custom",
      "command": "npx",
      "args": ["-y", "pi-acp"],
      "env": {}
    }
  }
}
```

## Features

- Streams assistant output as ACP `agent_message_chunk`
- Maps Pi tool execution to ACP `tool_call` and `tool_call_update`
- Emits file locations and structured edit/write diffs when enough file context is available
- Persists ACP-to-Pi session mappings in `~/.pi/pi-acp/session-map.json`
- Loads Pi prompt files from `~/.pi/agent/prompts/**/*.md` and `<cwd>/.pi/prompts/**/*.md`
- Exposes adapter-side slash commands for editor usage
- Supports Zed terminal auth metadata through `pi-acp --terminal-login`
- Checks for newer Pied ACP and Pi releases at startup
- Supports session history in compatible ACP clients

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
    "pi": {
      "type": "custom",
      "command": "pi-acp",
      "args": [],
      "env": {
        "PI_ACP_ENABLE_EMBEDDED_CONTEXT": "true"
      }
    }
  }
}
```

## Slash Commands

Built-in adapter commands:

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

The practical rule for this fork is to keep Pied-specific release/update behavior explicit while preserving the `pi-acp` package surface expected by existing clients.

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

## Limitations

- ACP filesystem delegation (`fs/*`) and terminal delegation (`terminal/*`) are not implemented; Pi reads, writes, and executes locally.
- MCP servers are accepted in ACP params and stored in session state, but they are not wired through to Pi by this adapter.
- Assistant streaming is currently sent as `agent_message_chunk`.

## License

MIT. See [LICENSE](./LICENSE).
