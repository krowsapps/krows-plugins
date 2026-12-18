<p align="center"><img src="assets/logo.png" width="96" alt="Krows"></p>

# Krows for Claude and ChatGPT

Official plugins of [Krows](https://krows.app), the platform where small companies run invoicing, payments, expenses, accounting, taxes, team and documents.

Connect your company and ask how it is doing, which invoices are overdue, who your best clients are or what you spent this month. With your permission, Krowsy, the assistant inside Krows, also does the work: it creates and sends invoices, chases payments, books expenses, writes to clients and uses the apps your company connected to Krows.

## Claude

Add this repository as a plugin marketplace and install Krows:

```
/plugin marketplace add krowsapps/krows-plugins
/plugin install krows@krows
```

Or connect it as a connector in Claude with the server `https://mcp.krows.app`.

## ChatGPT

The ChatGPT plugin lives in [`chatgpt/`](chatgpt). It uses the same server, `https://mcp.krows.app`.

## How it works

Both plugins talk to the Krows MCP server at `https://mcp.krows.app`. You sign in with your Krows account, pick the company and choose read only, or read and ask Krowsy to do things. Krows only shares data from the company you choose and never salaries or personal data of your team. You can disconnect at any time in Krows, under Connectors.

Privacy: https://krows.app/privacidad. Terms: https://krows.app/terminos. Support: hello@krows.app.

## License

MIT
