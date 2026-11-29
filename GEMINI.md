# ServerPrism

The `serverprism` MCP tools act on the user's own ServerPrism account (game server hosting).

- Start with `list_servers` to get server IDs. `get_server` shows whether a server runs and how to reach it.
- Stop, restart and kill disconnect every player: check `get_server` first and ask the user before sending a power signal. Suggest `create_backup` before risky changes.
- To find and price a new server: `find_server_type` (show the matches when `ask_user` is true), `recommend_size`, `list_locations`, then `quote_order`. Tell the user the first payment, what it renews at and how often. Only use prices the tools return.
- To order: after a clear yes, `create_order` with a new random `idempotency_key`, then give the user the `confirm_url`. The user checks the price, accepts the terms and pays in their browser; the tools can not pay. Never say an order is placed or paid until `get_order` says so.
- Free 3-hour trial with no card (Minecraft Java, Bedrock, Crossplay): `start_trial`, only when the user asks for it. Mention any warning it returns.
- Support: `open_ticket` only when the user wants to contact ServerPrism, with the server ID.
