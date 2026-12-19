---
description: Publish this game on PlayDrop and get its playable link
argument-hint: "[private|unlisted|public]"
---

Publish the game in this project on PlayDrop and give me its playable link.

Read `get_documentation({topic:"publishing"})`. Prefer `prepare_catalogue_upload` and `complete_catalogue_upload`
with the built folder. Unpack a ZIP or `.play` locally first. Only if files cannot be transferred, use `upload_game`
for a self-contained HTML game up to 10 MiB without SDK features. Keep the source project here.
If I ask to release an existing tested draft, use `publish_game_version` for that exact version without re-uploading.

Find an existing game with `list_games` and preserve its identity on updates. If the arguments name a visibility
(arguments: $ARGUMENTS), use it exactly: `private` for owner-only testing, `unlisted` for anyone with the link,
`public` for discovery. For a new link for friends with no other audience, use `unlisted`. Say who can play
before uploading or releasing a version. Ask if the game is ambiguous and confirm before changing a live
game's audience.
For publication without a specified audience, a new game takes my saved setting (`get_account` shows
`publishing.defaultVisibility`) and an update keeps the game's current `gameVisibility` from `list_games`;
`upload_game` does both when visibility is left out.
For a private test, return `playtestUrl` or the private version's `url` for me to open on a phone or computer
signed in to my account. Only return `shareUrl` for a public or unlisted game.

If PlayDrop's tools are unavailable, ask me to run `/mcp`, select `plugin:playdrop:playdrop` and choose Authenticate.
