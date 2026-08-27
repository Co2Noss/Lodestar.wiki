# Dashboard

Dashboard is a layout of widgets you pick, not a second copy of Today.

## Canvas

Tiles sit on a **12 × 18** canvas that exists only on that tab and grows down to **36** rows when you add more. Drag a tile to move it. Drag the right edge, bottom edge, or corner to resize it. Tiles cannot overlap.

**Compact up** (edit mode) packs tiles toward the top, keeping their x when they still fit side by side.

Edit mode lists each addable tile's size in cells (`6×4`). If the canvas is packed, Add grows it down. If it is already at 36 rows, the new tile uses leftover space, or chat says the canvas is full.

Picking up a tile lifts it, leaves a ghost that says "Drop here" in the old cell, and outlines empty rooms that are large enough with a bordered plus. If nothing else fits — a full-width tile with only a half-width hole left — no plus appears.

## Default tiles

Overview, Jump, Professions, and Next start at half width (6 × 4 cells), the same size as WoW Token and the other addable tiles. You can still stretch any of them. The Professions tile shows icons for your two primaries; click one to open that profession in front of Lodestar, or click again to close it.

## Edit dashboard

Edit dashboard to add, remove, or reset tiles. While you are editing, a tile
shows **only its settings**, not live Honor, gold, house favor, or dungeon
icons. Click Done editing to see the data again. Built-in tiles:

- Overview, Jump, Professions, Next
- Great Vault, Tracked, Warband, Weekly reset
- **WoW Token** — the price from `C_WowTokenPublic`, not an invented auction house. Letters show gold, silver, and copper. A trend only appears after Lodestar has seen more than one live price. In edit mode you can switch **Coin icons** / **Letters**, **Color**, **Separators**, and **Bars** / **Line**.
- **Rares** — only if HandyNotes is loaded (pins still need a notes pack)
- **Mythic+** — the client's overall dungeon score (`C_ChallengeMode.GetOverallDungeonScore` / mythic rating), plus this season's dungeon maps with the highest key painted on each. Raider.IO colours the score and fills the player tooltip when it is loaded. Click the tile to open the client's Mythic+ Dungeons tab; click again to close it. Opening that tab hides the dashboard tooltip and raises only the group-finder window, so a dark box does not sit over the tab. Click a dungeon whose Keystone Hero teleport is in your spellbook to cast it (`SecureActionButton` `type=spell`, the same class as Readiness bag slots); an accent border marks those, and the main window closes. Lodestar matches the client's dungeon name to spells already in the book (including flyouts, ignoring case and a leading "The") and does not invent teleport spell IDs. Edit mode toggles Score, Dungeons, and Teleport.
- **Gold** — gold across characters Lodestar has seen, plus the warband bank when the client reports it. Hover lists each character's share. Lodestar does not invent an auction house. Edit mode uses the same gold format controls as WoW Token.
- **Currencies** — this expansion's currencies from the client's list by default, coloured by rarity. Edit mode toggles what to track (no live amounts on the tile until Done editing). Hover uses `SetCurrencyByID`, the same tooltip as the currency tab. Click opens that tab; click again closes it.
- **PvP** — honor level plus seasonal ratings. Edit mode lists 2v2, 3v3, Shuffle, Blitz, and RBG so the Honor line cannot clip a bracket.
- **Item Level** — equipped average and best-in-bags from the client, coloured by rarity. Each slot icon shows that piece's item level in its rarity colour, a red border when a permanent enchant is missing, and a yellow caution when the client reports an empty gem slot. Helm and rings take both; shoulder takes enchants; wrist takes sockets; back takes neither. A gemmed ring is not flagged for sockets. Missing flags are listed beside the gear so two on one piece never overlap. Hover a slot for that item's tooltip. Click opens the character panel; click again closes it. Edit mode toggles Bags, Slots, and Flags.
- **Readiness** — food, flask, augment rune, and weapon oil or whetstone for this expansion, from bags and player auras (Well Fed, flask/phial, augment, `GetWeaponEnchantInfo`). Item IDs come from the client, not a Midnight catalog. An accent border means the buff is up; a warning border means you have the item and the buff is missing. Click a slot to use that bag item through a `SecureActionButton` (addon Lua does not call `UseContainerItem`). Edit mode toggles Food, Flask, Rune, and Weapon.
- **Housing** — house name, neighborhood, level, and favor the client reports, with a bar toward the next house level. **Dashboard** opens the client's Housing Dashboard; click again to close it. **Teleport** uses `C_Housing.TeleportHome` when a house GUID exists (from the click, not through `pcall`). Edit mode toggles those buttons.
- **Battle Pets** — unique pets and your battle team from `C_PetJournal`. Click the tile to open the pet journal; click again to close it. Click a slotted pet to summon it. Edit mode toggles Count, Team, and Summoned. Lodestar does not invent a Midnight pet catalog.
- **Calendar** — this week and next from `C_Calendar`, including holidays, guild events, and invites. Click opens the client's calendar; click again closes it. Edit mode toggles each week.
- **Guild** — guild name, your rank from `GetGuildInfo`, and who is online, with the emblem centered underneath. Click opens Communities; click again closes it. Edit mode toggles Rank and Emblem.
- **Delver's Journey** / **Preyhunter's Journey** — this season's rank from the client, with a bar toward the next rank. Click opens the Adventure Guide Journeys tab; click again closes it. Edit mode toggles the progress bar.

Tiles fill the chrome they sit in. Hover a tile for a tooltip. Mythic+ uses your player tooltip (`RaiderIO.ShowProfile` or `SetUnit("player")`) and refreshes when you hold shift.

Rares stay out of the add list until HandyNotes is loaded. Mythic+, Gold, Currencies, PvP, Item Level, Readiness, Housing, Battle Pets, Calendar, Guild, and the journey tiles do not.

Great Vault still opens the client's chest; click Vault again to close it. Clicking vault slots opens Lodestar's breakdown. Open on Professions still opens the profession tabs.

Other addons can pin a tile with `Lodestar:RegisterWidget`. See [[Widgets]].
