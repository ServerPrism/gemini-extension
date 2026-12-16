# ServerPrism for Antigravity and Gemini CLI

Order and manage Minecraft, modpack and other game servers, and always-on AI agent servers, at [ServerPrism](https://serverprism.com) from Antigravity or Gemini CLI.

## Install

```
gemini extensions install https://github.com/ServerPrism/gemini-extension
```

Then start Gemini CLI and run `/mcp auth serverprism` (or call any ServerPrism tool) to sign in to ServerPrism in your browser. New customers can create an account in the same window.

## What it can do

- Status, start, stop, restart, console commands and output, backups, AI agent balance and support tickets for your servers.
- Find the right server software or modpack (ATM11, GTNH, Cobbleverse...), size it, quote the exact price, start a free 3-hour trial, and prepare an order. You always confirm and pay on a ServerPrism page in your browser; Gemini can not pay for you.

## Antigravity

```
agy plugin install https://github.com/ServerPrism/gemini-extension
```

Then open `/plugin`, expand serverprism under Installed and choose Sign in (or call any ServerPrism tool). This repo is a native Antigravity plugin (`plugin.json`, `mcp_config.json`, `rules/GEMINI.md`) and passes `agy plugin validate --strict`. In the Antigravity editor you can instead add the server with `serverUrl` set to `https://serverprism.com/api/mcp` in `mcp_config.json`.

Full tool list and setup for other AI apps: https://serverprism.com/mcp. Privacy: https://serverprism.com/privacy-policy. Support: https://serverprism.com/contact.
