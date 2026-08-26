# Widgets

Other addons can pin a [[Dashboard]] tile after Lodestar loads. Lodestar does not scrape other addons' frames.

```lua
Lodestar:RegisterWidget({
  id = "myaddon_foo",
  title = "Foo",
  defaultSize = "half", -- or defaultW / defaultH in canvas cells
  available = function(self)
    -- optional; return false to keep the tile out of the add list
    return true
  end,
  render = function(self, parent, width, height)
    -- parent is a frame; height is the tile body. Return the height you used.
    return height or 40
  end,
})
```

`id` and `title` are required. `render` is required. Re-registering the same `id` replaces the spec.

`self.dashboardEdit` is true while the player is arranging tiles. Built-in tiles paint **settings only** in that mode (no live Honor, gold, or house favor). Third-party tiles can do the same; they do not have to.

## Size

The canvas is 12 columns by 18 rows. Minimum tile is 3 × 2. `defaultSize = "half"` starts at 6 × 4; anything else starts at 12 × 4 unless you set `defaultW` / `defaultH`.

Players can still drag and resize. Tiles cannot overlap.

## Availability

Gold farms and rares stay off the add list until their addon is actually there. Mythic+, Warband Gold, Currencies, PvP, Item Level, Housing, Calendar, Guild, and the journey tiles stay on the list and read the client when optional addons are missing. Use `available` the same way: return false until your data exists. Stay quiet rather than inventing prices, coordinates, or quest IDs.
