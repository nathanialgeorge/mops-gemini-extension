# Mops for Gemini CLI

Official Gemini CLI extension for [Mops](https://mops.bot). It connects Gemini CLI to the Mops remote MCP server at `https://mops.bot/mcp`.

## Install

```bash
gemini extensions install https://github.com/nathanialgeorge/mops-gemini-extension
```

Restart Gemini CLI after installing.

## Sign in

Mops uses OAuth. The first time Gemini CLI connects, it opens your browser so you can sign in to Mops and approve access. No API key is needed.

If the connection is not signed in yet, run `/mcp auth mops` inside Gemini CLI.

## Check the connection

Run `/mcp list` inside Gemini CLI. The `mops` server should be listed with its tools.

## Update

```bash
gemini extensions update mops
```

## Links

- Website: https://mops.bot
- MCP endpoint: https://mops.bot/mcp

## License

MIT
