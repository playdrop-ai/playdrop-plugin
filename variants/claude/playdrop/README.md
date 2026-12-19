# PlayDrop for Claude Code

Make a browser game with Claude Code, test it on your phone and share a PlayDrop link with friends. This plugin adds the
`playdrop-ai` skill and a connection to PlayDrop's remote MCP server.

In Claude Code 2.1.275 or later, install with one command.

```text
/plugin install playdrop --marketplace playdrop-ai/playdrop-plugin
```

On older versions run `/plugin marketplace add playdrop-ai/playdrop-plugin`, then `/plugin install playdrop@playdrop`.

Run `/mcp`, select `plugin:playdrop:playdrop` and choose Authenticate to sign in to your PlayDrop account.
Use `/playdrop:publish private` for a private test, or ask Claude Code for a public or unlisted link.

## Try it

- “Make a racing game I can play on my phone. Let me steer by tapping left or right.”
- “Upload this game privately to PlayDrop and give me a link to test it on my phone.”
- “Publish this game on PlayDrop as unlisted and give me a link to send friends.”

Only you can open a private test while signed in. Anyone with an unlisted link can play. To make your
game discoverable, ask for a public release. You can publish directly or release the version you tested.

Publish a single HTML game, or a full package with listing media, PlayDrop SDK features and hosted servers
with MongoDB. Games play on the web and in PlayDrop's iOS, Android, Windows and macOS apps. Test privately first
when needed. `get_documentation({topic:"index"})` lists every current guide; send feedback through MCP.

- [Setup for Claude Code](https://www.playdrop.ai/create/connectors/claude-code)
- Documentation: https://www.playdrop.ai/create/learn
- Source and other clients: https://github.com/playdrop-ai/playdrop-plugin
- Support: support@playdrop.ai

MIT licensed. The PlayDrop service is operated separately under its own terms and privacy policy.

## Privacy and data handling

This package runs no local commands, hooks or background jobs. It supplies a skill and an HTTPS connection to
`https://mcp.playdrop.ai/mcp`. After you sign in and authorize PlayDrop, tool calls can read your account and games,
fetch documentation, submit feedback, and upload the game files and listing metadata you ask to publish. Uploads
may include source code, images, videos and optional game-server code. Public uploads are visible to others;
private uploads are for testing. The plugin does not collect conversation transcripts itself.

See the [PlayDrop privacy policy](https://www.playdrop.ai/legal/privacy) for service data handling and contact
support@playdrop.ai for help or data requests. The bundled [PlayDrop icon](assets/playdrop-icon-large.png) is a
512×512 PNG.
