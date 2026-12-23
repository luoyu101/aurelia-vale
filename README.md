# Aurelia Vale — A Living Open World

A complete 2D top-down open-world game in a **single `index.html` file** (~145 KB).
No build step, no external dependencies, no assets — open it in any modern browser
(double-click, or serve from any static host) and play. Keyboard **and** touch.

This is not a generic farm-and-fight loop. **The world changes because you are in it.**

## The Big Ideas

### 🌱 The world remembers you
- **Plant forests.** Chop trees for seeds, plant saplings with **T**, and watch them
  grow into real, harvestable trees (faster in spring rain, slower in winter).
  Trees planted near the village raise its prosperity.
- **Build a bridge** (30 wood + 10 stone) across the lake to a **Secret Island**
  with a Golden Tree whose fruit fully heals — or wins huge friendship as a gift.
- **Grow the village.** Questing and donating (wood / stone / coins / gems at the
  plaza board) raise prosperity through 4 stages:
  *Sleepy Hamlet → Growing Village* (lamps, flower beds, market stall) →
  *Bustling Town* (fountain, bakery, **Baker Rosa moves in**) →
  *Thriving Vale Capital* (grand hall, banners, a golden cat statue, **Bard Milo arrives**,
  better shop prices).

### 🍂 Enchanted seasons
The vale's seasons turn with each dawn: **Spring** (flowers, fast growth),
**Summer** (berries give double), **Autumn** (mushrooms plump up, leaves fall),
**Winter** (the lake freezes solid — walk across it, ice-fish; berry bushes are bare).
Terrain, trees, roofs and NPC dialogue all change with the season.

### 🤖 Pixel, your mechanical AI cat
A glowing cyber-cat companion (metal plates, light whiskers, forehead chip, pulsing
core) who **fetches treasure** (digs up coins/berries/seeds, retrieves drops),
**glows and beeps near hidden secrets**, and **scratches monsters** in combat.
Feed her with **G** (fish is her favourite) to raise affinity through 4 levels:
faster fetching → harder scratches + chests marked on the minimap → golden form
that sometimes brings you gems.

### 🌙 The night spirit world
After dark, **ghost spirits** and fireflies drift out. Catch spirits with your sword
for rare **spirit essence** (elixirs, top-tier gear). But monsters move and hit
30% harder at night — and drop better loot. Light the **lighthouse** at night and
every unopened chest glows on your minimap, its beam sweeping the shore.

### ☄ Living events
- **Meteor showers** on some nights: 3 meteor rocks crash into the vale (marked on
  the minimap) — mine them for **Star Shards**.
- **The Caravan** visits every other day (9:00–17:00) with rare goods.
- **Monster raids**: at dusk, raiders converge on the village plaza from all four
  roads. Defend the village HP bar; victory pays coins and prosperity.

### 👑 Gloomhorn, Guardian of the Ruins
A boss with a health bar, **telegraphed charge attack**, **ground-slam AoE ring**,
and **slime summons** at half health, guarding the Grand Ruin Treasure.
He respawns every 3 days.

## The World

160 × 120 procedurally generated tiles (seeded — the same vale every visit):
meadows, pine forest, a lake with a secret island, eastern desert with an oasis,
snowy north, rocky highlands, and the village. Eight landmarks to discover —
🗼 Lighthouse, 🌊 Whisper Falls, ⛏ Crystal Mine, 🏛 Ancient Ruins, 🌴 Desert Oasis,
⛩ Snow Shrine, 🏝 Secret Island, 🌳 Elder Tree — each with lore, treasure chests
(7 total), and fast-travel waypoints you unlock by visiting.

## Systems

- **Quests**: 8-quest main chain + 3 side quests (fishing, planting, spirits),
  quest tracker with giver markers, full quest log.
- **NPCs with lives**: 8 villagers (2 move in as the town grows) who work by day,
  walk home at night and sleep (Z z over the roof). **Gift** them food with **G**
  to build friendship — unlocks special dialogue, lore hints and shop discounts.
- **Fishing**: cast at any shore (**E**), wait for the ❗, reel in minnows, trout,
  or a 1-in-50 Golden Koi. Faster at Whisper Falls; ice fishing in winter.
- **Cooking**: campfire recipes — berry jam, grilled fish, mushroom stew,
  spirit elixir (full HP + speed).
- **Gear**: Smith Odo forges Sword / Armor / Boots through 3 tiers each
  (coins, stone, gems, essence, star shards).
- **Shops**: merchant (sell anything, loyalty pricing), baker, caravan rares.
- **Codex & achievements**: 22 discoverable entries (creatures, plants, treasures,
  places) and 18 achievements paying coin rewards. Press **C**.
- **Building**: your own 4-stage cabin (rest inside to heal).
- **Audio**: fully synthesized WebAudio SFX (swing, hits, coins, quest jingles,
  cat meows, birdsong by day, crickets by night) with a mute toggle. No audio files.
- **Minimap**: terrain (season-tinted), landmarks, waypoints, chests (when revealed),
  meteors, caravan, boss, enemies, villagers, Pixel, and your viewport.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move / Sprint | WASD / arrows · Shift | Joystick (push far to sprint) |
| Talk / Gather / Fish / Open | E | ACT |
| Attack | Space / J | ATK |
| Plant tree | T | PLANT |
| Gift villager / Feed Pixel | G | — |
| Eat / heal | H | EAT |
| Bag · Quests · Codex · Travel | I · Q · C · V | top buttons |
| Pause | Esc / P | ⏸ |

## Saving

Auto-saves to `localStorage` every 12 seconds and on major events — position, gear,
inventory, quests, village prosperity, bridge, chests, codex, achievements,
friendships, saplings, cat affinity, day/season. **Backward compatible** with v1 saves.

## Tech Notes

- Pure HTML5 Canvas + vanilla JS, `requestAnimationFrame`, delta-time updates.
- Seeded value-noise terrain; spatial grid for resource nodes; viewport-culled
  rendering; particle caps; y-sorted depth; day/night + weather + seasonal palettes.
- Verified headlessly: JS syntax check plus a 49-assertion smoke test driving the
  real game code (movement, harvest, planting/growth, cat feeding, gifting, dialogue,
  fishing, chests, bridge, village Lv3, boss kill, raid win/leak, meteor mining,
  spirit catching, frozen-lake walking, caravan/shops/forge/cooking/donating,
  fast travel, NPC sleep schedule, boss skill cycle, save/load round-trip,
  and v1-save compatibility).
