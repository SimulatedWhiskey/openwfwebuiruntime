# OpenWF WebUI Runtime Bridge

Shared SpaceNinjaServer extension for `Any Ability Loadout`, `Enemy Level Control`, `10x Riven Stats`, and `Universal Item Stat Editor`. The source tree contains the WebUI, APIs, MongoDB persistence, validation, local Bootstrapper message bridge, generated native ability metadata, and runtime engine-stat mappings used by those scripts.

For `Any Ability Loadout`, every WebUI save also generates `OpenWF\Metadata Patches\Runtime Ability Loadouts.txt`. On the next complete game launch, the selected abilities become the PowerSuit's native four-slot list. This lets the stock HUD use each compatible ability's icon, name, description, cooldown, charge, and duration tracking. Matching Warframe ability augments are made equippable on the customized frame automatically.

For `Universal Item Stat Editor`, the WebUI exposes labeled stat rows rather than raw metadata. It preserves per-account, per-item values and replays engine-native Warframe, movement, companion, and weapon upgrades on login through `Universal Item Stats.pluto`.

For `10x Riven Stats`, the server resolves Rivens equipped in the active primary, secondary, and melee configurations, then sends the exact Riven type and fingerprint only for that weapon type. The client keeps the normal equipped Riven and attaches nine identical live copies.

## Installation

1. Back up or commit the recipient's SpaceNinjaServer worktree.
2. Copy the contents of this package's `SpaceNinjaServer` directory over the matching paths in the recipient's SpaceNinjaServer checkout.
3. Merge `Config Fragments\config.gameplay.json` into the active `SpaceNinjaServer\config.json`. Do not replace the active config file.
4. From SpaceNinjaServer, run `npm install` if dependencies are not installed, followed by `npm run build`.
5. Restart SpaceNinjaServer. Ability metadata changes require a complete game relaunch. Universal runtime stat changes are sent on Save and login, though changing or removing a stacking value may require a fresh avatar/game launch.

The copied server files are an integrated snapshot because both features touch common WebUI and login-replay files. They target the same SpaceNinjaServer revision as the source installation; manually merge them when using a different revision.

The metadata patch is account-specific and is generated at runtime; do not copy a donor's generated `Runtime Ability Loadouts.txt`. Some NPC/internal abilities do not implement player HUD state or accept Warframe stat/mod hooks, so the engine may still omit a tracker or reject an augment for those resources.

No database contents, login credentials, user configuration, build output, generated account metadata, or `node_modules` are included.
