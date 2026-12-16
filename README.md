# Firedrill MCP server (retired repository)

[Firedrill](https://firedrill.run) tests web apps with AI users. Each AI user has its own
persona and goal, uses your app in a real browser, on localhost or a deployed address, and
reports what happened, with evidence and next steps. Results are simulated behaviour, not
measured human behaviour, and there is no pass or fail.

The Firedrill MCP server is hosted. There is nothing to install from this repository.

## Connect

The server is at `https://mcp.firedrill.run` (Streamable HTTP, sign-in in the browser, no API
key):

```sh
claude mcp add --transport http firedrill https://mcp.firedrill.run
codex mcp add firedrill --url https://mcp.firedrill.run && codex mcp login firedrill
```

Or let the Firedrill CLI set up Claude Code, Codex, Grok Build (Cursor) and VS Code for you:

```sh
npx -y @firedrill-run/cli setup
```

## Where things are now

- Web app: [app.firedrill.run](https://app.firedrill.run)
- Docs: [docs.firedrill.run](https://docs.firedrill.run), including
  [Connect a coding agent](https://docs.firedrill.run/agents/setup)
- CLI: [`@firedrill-run/cli`](https://www.npmjs.com/package/@firedrill-run/cli) (command `firedrill`)
- Skill and plugins: [firedrill-tools/firedrill-skills](https://github.com/firedrill-tools/firedrill-skills)

## This repository

This repository holds the metadata for the official MCP Registry entry
`io.github.firedrill-tools/firedrill` ([`server.json`](server.json)). The other files are the
client source of an earlier Firedrill product, kept for history only. That product and its
packages are retired; don't install or run them.

## License

See [LICENSE.md](LICENSE.md).
