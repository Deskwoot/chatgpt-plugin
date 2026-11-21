# Deskwoot for ChatGPT

ChatGPT plugin that connects ChatGPT to [Deskwoot](https://deskwoot.com), a help desk for customer support, through Deskwoot's remote [Model Context Protocol](https://modelcontextprotocol.io/) server at `https://deskwoot.com/api/mcp`.

Ask what waits for you, read a conversation with its customer, search your help center, write private notes for your team and prepare replies, all from a chat.

## Connect

Sign in is OAuth against Deskwoot (Dynamic Client Registration or a Client ID Metadata Document, with PKCE). There is no API key to paste. Deskwoot's sign in and consent page always open on deskwoot.com.

On the consent page you choose how ChatGPT works in your workspace:

- **As your personal assistant.** It works in your name and sees only what you see.
- **As its own AI teammate.** It gets its own name in your team and works the conversations it is given.
- **To set up Deskwoot for you.** It sets up Fynn and the live chat as you would and gives you the links for everything else. It never reads conversations or contacts.

## What Deskwoot checks

Deskwoot checks every call on its own server:

- A new agent writes only drafts until a person in your team approves its rules.
- Risky replies always wait as drafts for a person.
- Refunds, cancellations and shipments are only proposals that a person makes in Deskwoot.
- Replies are marked as written by AI unless the workspace owner switches that label off.
- No agent approves drafts, exports or deletes your workspace, or sees conversations and contacts you keep from AI agents.

## Contents

- `plugin.json`: the plugin manifest with the listing texts in English, German, Spanish, French and Brazilian Portuguese.
- `mcp.json`: the Deskwoot MCP server with OAuth.
- `skills/deskwoot`: how to work in a Deskwoot workspace.
- `skills/deskwoot-setup`: how to set up a Deskwoot workspace and add the live chat to a website.

## Links

- Website: https://deskwoot.com
- MCP docs: https://deskwoot.com/mcp
- Help: https://help.deskwoot.com
- Privacy: https://deskwoot.com/privacy (section 9e, Connected AI Agents)
- Terms: https://deskwoot.com/terms (section 6a)
- Security reports: security@deskwoot.com

## License

MIT, see [LICENSE](LICENSE). Deskwoot is a product of Neltacore LLC.
