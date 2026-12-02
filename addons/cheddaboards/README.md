# CheddaBoards SDK 2.6.1

Online leaderboards, achievements, display names, cloud saves and sign-in
for Godot 4.6+.

- Docs: https://docs.cheddaboards.com/quickstart/godot
- Changelog: https://github.com/cheddatech/cheddaboards-godot-addon/blob/main/CHANGELOG.md
- Status: https://status.cheddatech.com

Enable the plugin in Project Settings → Plugins to register the
`CheddaBoards` autoload. `SetupWizard.gd` (File → Run) writes your API
key in. `ui/DeviceCodeLogin.tscn` is a drop-in sign-in popup.

## Names

Every player has a display name they can set in any language, and a unique
handle underneath (new players get one like `SwiftOtter42`). Two calls cover
it:

- `CheddaBoards.get_entry_name(entry)` for a leaderboard row
- `CheddaBoards.get_shown_name()` for the signed-in player ("" = guest)

`CheddaBoards.set_display_name("田中 太郎")` changes it; listen for
`display_name_changed` and `display_name_error`. Godot's default font has no
Japanese, Chinese or Korean glyphs, so add a fallback font (Noto Sans CJK
works) if you want those names to render.

## Cloud saves (Pro)

Players with a linked account can keep their save on CheddaBoards and pick
it up on another device: `save_cloud(slot, data)`, `load_cloud(slot)`,
`list_cloud_saves()`. Cloud saves come with the Pro tier and are on by
default for a Pro developer's games, with nothing to switch on. The Cloud
Saves tab in the developer dashboard shows each game's limits.

MIT licensed.
