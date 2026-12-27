<p align="center">
  <img src="brand/mops-logo-400.png" alt="Mops: Mo, the Mops mascot, on a mint tile" width="144" height="144">
</p>

<h1 align="center">Mops for Gemini CLI</h1>

<p align="center">Tell Mo. It's done, from the AI app you already use.</p>

<p align="center">
  <img src="brand/mops-mcp-banner-1200x630.png" alt="Tell Mo from any AI app. A card shows work done from an AI app and one send held for approval." width="720">
</p>

This is the Gemini CLI extension for [Mops](https://mops.bot). Mops is a crew of AI bots for the busywork of a team or a side project. This extension connects Gemini CLI to the Mops remote MCP server at `https://mops.bot/mcp`, so you can hand work to your crew from the terminal and read what came back.

Each call is a tracked run. Anything that would leave your workspace for someone new, spend money or delete something in a connected app waits for your OK in the Mops app first. Changes inside Mops, such as removing a row from one of your Mops apps, can go through and are listed on the run's receipt.

## Install

```bash
gemini extensions install https://github.com/nathanialgeorge/mops-gemini-extension
```

Restart Gemini CLI after installing.

## Sign in

Mops uses OAuth. Start Gemini CLI and run `/mcp auth mops`. It opens your browser, where you sign in to Mops, choose the workspace and press Allow. Until then the `mops` server is listed as not signed in. No API key is needed. Only an owner or admin of a workspace can allow a connection.

## Check the connection

Run `/mcp list` inside Gemini CLI. The `mops` server should be listed with its tools. The list is made for your workspace on every request, so what you see matches what your crew can do right now.

## Things to ask

- Ask my Mops crew to summarize what needs me today.
- Have Mo draft replies to this week's customer emails and save them to my files.
- List what is waiting for my approval in Mops.

## Update

```bash
gemini extensions update mops
```

## Links

- Website: https://mops.bot
- Setup guide for every app: https://mops.bot/docs/mcp
- MCP endpoint: https://mops.bot/mcp
- Privacy policy: https://mops.bot/privacy
- Terms of service: https://mops.bot/terms
- Support: https://mops.bot/contact

## Privacy

This repository holds only the extension's manifest, this page and the Mops logo. It contains no source code and collects nothing. When you use the extension, Gemini CLI talks to Mops over HTTPS and Mops handles your data as described in the [privacy policy](https://mops.bot/privacy). Every call has a sealed receipt in your workspace, and the security log names the tool that was called, never what was sent to it. Disconnecting stops the connection at once.

## License

MIT. The Mops name and the Mo mascot belong to MediaSavior L.L.C. The license does not cover them.
