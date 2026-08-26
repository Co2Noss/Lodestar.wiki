# Dashboard

Dashboard is a layout of widgets you pick, not a second copy of Today.

## Canvas

Tiles sit on a **12 × 18** canvas that exists only on that tab. Drag a tile to move it. Drag the right edge, bottom edge, or corner to resize it. Tiles cannot overlap.

**Compact up** (edit mode) packs tiles toward the top, keeping their x when they still fit side by side.

Picking up a tile lifts it, leaves a ghost that says "Drop here" in the old cell, and outlines empty rooms that are large enough with a bordered plus. If nothing else fits — a full-width tile with only a half-width hole left — no plus appears.

## Default tiles

Overview, Jump, Professions, and Next start at half width (6 × 4 cells), the same size as WoW Token and the other addable tiles. You can still stretch any of them.

## Edit dashboard

Edit dashboard to add, remove, or reset tiles. Built-in tiles:

- Overview, Jump, Professions, Next
- Great Vault, Tracked, Warband, Weekly reset
- **WoW Token** — the price from `C_WowTokenPublic`, not an invented auction house. A trend only appears after Lodestar has seen more than one live price. In edit mode you can switch **Coin icons** / **Letters**, **Color**, **Separators**, and **Bars** / **Line**.
- **Gold** — only if TSM, Auctionator, or RECrystallize is loaded and the Gold goal is on
- **Rares** — only if HandyNotes is loaded (pins still need a notes pack)

Tiles that need another addon stay out of the add list until that addon is loaded.

Great Vault still opens the client's chest. Clicking vault slots opens Lodestar's breakdown. Open on Professions still opens the profession tabs.

Other addons can pin a tile with `Lodestar:RegisterWidget`. See [[Widgets]].
