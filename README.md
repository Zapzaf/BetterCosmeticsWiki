# BetterCosmetics

A cosmetics plugin for **Paper and Purpur, Minecraft 1.21 through 26.x**, by ZapZaf Studios. Hats,
outfits, weapon skins, hand items, backpacks, balloons, pets and particle trails, with menus, dyeing
and a preview mirror. It uses the Paper API alone: no NMS, no packet library, no other plugin
required.

- **Download:** [BetterCosmetics on Spigot](https://www.spigotmc.org/resources/bettercosmetics.141472/)
- **Questions, suggestions and bug reports:** [Discord](https://discord.gg/uEtWwAy9GY)
- **Default files:** every config, cosmetic and menu file the plugin creates is in [`defaults/`](defaults/).

## Supported versions

One jar runs on every version below. Features that need a newer server are detected at startup.

| Server | Java | Notes |
|---|---|---|
| 1.21 – 1.21.3 | 21 | `item-model` is unavailable (use `model-data`); the preview mirror uses an armor stand wearing your head. |
| 1.21.4 – 1.21.8 | 21 | `item-model` works; preview uses the armor stand. |
| 1.21.9 – 1.21.11 | 21 | Everything, including the skinned mannequin preview. |
| 26.1 – 26.4 | 25 | Everything. |

## Installing

1. Download `BetterCosmetics-<version>.jar` and drop it into your server's `plugins/` folder.
2. Start the server. BetterCosmetics creates `plugins/BetterCosmetics/` with its config, starter
   cosmetics and menus.
3. Open the menu in game with `/cosmetics`.

PlaceholderAPI, LuckPerms, Nexo, Oraxen, ItemsAdder and CraftEngine are optional. Folia is not
supported.

## Features

| Slot | How it is shown |
|---|---|
| `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`, `MAINHAND`, `OFFHAND` | Fake equipment sent to nearby players, and to the wearer too (`show-own-equipment`): they see it in third person and in their inventory. A `MAINHAND` cosmetic is shown to other players only. The real item stays in the inventory. In creative it shows only over empty slots, and display items are tagged so they can never be taken as real items. Off in spectator; never covers a real elytra or off-hand item, and never shows a pumpkin overlay. Optional "only when the slot is empty" per slot, and enchantment glint copied from the real item. |
| `SWORD`, `AXE`, `MACE`, `SPEAR`, `TRIDENT`, `BOW`, `CROSSBOW`, `SHIELD`, `FISHING_ROD` | Weapon skins. Everyone sees the skin in place of the real weapon, only while that kind of weapon is held, in either hand: a sword skin never covers a block, food or a pickaxe. One skin per weapon type can be worn at once, and a skin wins over a `MAINHAND` or `OFFHAND` cosmetic. The real weapon keeps its stats, enchantments and durability. The owner sees the skin in their own hand and hotbar in survival and adventure (`show-own-weapon-skins`), and the real weapon in creative. Shields and banners support `base-color` and `patterns`. |
| `BACKPACK` | An item display riding the player, kept on their back. Shown to everyone, its owner included (`backpack.show-to-owner: false` hides it from the owner). The owner sees it in third person only, so a big backpack does not block their view in first person (`backpack.hide-in-first-person`); it can still show there while looking well up. `backpack.gap` (default 0.12 blocks) keeps every backpack slightly off the back so it never sinks into armor. `rotation` turns a backpack around (plain vanilla blocks default to 180 so a chest's latch faces out; custom models default to 0). Hidden while swimming, crawling, gliding, riptiding or sleeping. Grows and shrinks with the scale attribute. |
| `BALLOON` | A floating item that follows on a lead and bobs gently. Grows and shrinks with the scale attribute. |
| `PET` | A small companion (a head, block or custom model) that walks beside the player, turns where it goes and hops while moving, or hovers with `float-height`. Optional name tag. Can be an animated ModelEngine or BetterModel model. No hitbox, AI or health, so it cannot be hurt, pushed or lost. Grows and shrinks with the scale attribute. |
| `TRAIL` | Particles in four styles: `FEET` (while walking), `AURA`, `HALO`, `SPIRAL`. |
| `TAG` | A chat tag such as `[LEGEND]`, shown by your chat plugin through `%bettercosmetics_tags%`. See [Chat tags](#chat-tags). |

- **Menus** built from `menus/*.yml`. A menu lists every cosmetic of the slots it names
  automatically, with pages, so a new cosmetic only needs an entry in `cosmetics/`.
- **Dyeing**: leather, potion and firework-star items, and colorable particles (`DUST`,
  `ENTITY_EFFECT`). Right-click an equipped dyeable cosmetic for a 16-color palette, or use
  `/bcos dye <slot> #rrggbb` for any color.
- **Preview mirror**: `/bcos preview` spawns a mannequin with your skin and cosmetics in front of
  you. Only you can see it. It turns slowly, and closes when you sneak or walk away.
- **Automatic hiding** in chosen worlds and game modes, while invisible or vanished, and while dead.
  Players can hide their own cosmetics too; that choice is saved.
- **Storage**: SQLite (`data.db`, no setup) or MySQL/MariaDB to share cosmetics across a network. Saved shortly after every change, on a background thread.
- **API and events** for other plugins.
- 47 starter cosmetics (including 5 pets, 12 particle trails, 10 weapon skins and 2 hand items) made
  from vanilla items, so
  everything works without a resource pack.

## Commands

The base command is `/bettercosmetics`, also available as `/bcos`, `/cosmetics` and `/cosmetic`.

| Command | Permission | Default |
|---|---|---|
| `/bcos` or `/bcos menu [menu] [player]` | `bettercosmetics.command.menu` | everyone |
| `/bcos equip <cosmetic> [player] [#color]` | `bettercosmetics.command.equip` | everyone |
| `/bcos unequip <slot\|all> [player]` | `bettercosmetics.command.unequip` | everyone |
| `/bcos dye <slot> [#color\|reset]` | `bettercosmetics.command.dye` | everyone |
| `/bcos hide \| show \| toggle [player]` | `bettercosmetics.command.<sub>` | everyone |
| `/bcos hideothers [on\|off]` | `bettercosmetics.command.hideothers` | everyone |
| `/bcos preview` | `bettercosmetics.command.preview` | everyone |
| `/bcos list [slot]` | `bettercosmetics.command.list` | everyone |
| `/bcos info [player]` | `bettercosmetics.command.info` | op |
| `/bcos give <player> <cosmetic>` | `bettercosmetics.command.give` | op |
| `/bcos revoke <player> <cosmetic>` | `bettercosmetics.command.revoke` | op |
| `/bcos reload` | `bettercosmetics.command.reload` | op |
| `/bcos migrate` | `bettercosmetics.command.migrate` | op |

Acting on another player needs `bettercosmetics.command.<sub>.other` (op by default). An admin who
equips a cosmetic on another player skips that player's unlock check.

`/bcos hideothers` (or the spyglass button in the main menu) stops a player seeing anyone else's
cosmetics: they see real armor and weapons, and no backpacks, balloons, pets or trails. Everyone else
still sees them as usual. The choice is saved with the player and kept after they log out.

## Unlocking cosmetics

A player can wear a cosmetic once they have unlocked it: they have its permission,
`bettercosmetics.cosmetic.<id>` (or the `permission` set in its config), or it was given to them
with the built-in unlocks. `bettercosmetics.cosmetic.*` unlocks everything.

`/cosmetics give <player> <cosmetic>` unlocks a cosmetic for good, until
`/cosmetics revoke <player> <cosmetic>`. It works for offline players who have joined before. By
default it runs a LuckPerms command from the console to give the cosmetic's permission:

```yaml
give-cosmetic-command: "lp user <player> permission set <permission> true"
revoke-cosmetic-command: "lp user <player> permission unset <permission>"
```

Set both to `""` to use the built-in unlocks instead: BetterCosmetics saves them itself in SQLite or
MySQL (so they follow players across a network), and no permission plugin is needed. If the
command is unknown, for example without LuckPerms, `give` uses the built-in unlocks too.
`/bcos info <player>` lists built-in unlocks, and `revoke` always removes them as well.

Placeholders: `<player>`, `<uuid>`, `<permission>` (the cosmetic's permission) and `<cosmetic>` (its id). The `%player%` style works too.

Set `cosmetics.require-permissions: false` to unlock everything for everyone.

Locked cosmetics are shown in the menus (marked as locked) so players can see what they could get. Set
`menu.hide-locked-cosmetics: true` to hide them from every menu and from `/bcos list`, so players
only see what they have unlocked. One menu can also hide them on its own with `show-locked: false`
under `cosmetics`.

## Storage: SQLite or MySQL

SQLite is the default and needs no setup. To share cosmetics across servers on a network, point
every server at the same MySQL or MariaDB database in `config.yml`:

```yaml
storage:
  type: mysql
  mysql:
    host: db.example.net
    port: 3306
    database: minecraft
    username: cosmetics
    password: "secret"
```

Then restart the server. `/bcos reload` does not switch storage. To keep existing SQLite data,
run `/bcos migrate` once: it copies `data.db` into MySQL and keeps whichever copy of a player is
newer, so it is safe to run more than once.

- **Drivers:** HikariCP and MySQL Connector/J are downloaded by Paper from Maven Central on the first
  start, then cached in `libraries/`. The server needs internet access on that first start.
- **Idle timeouts:** connections are pooled and replaced every 25 minutes, so MySQL's `wait_timeout`
  never leaves a dead connection behind.
- **Changing servers:** cosmetics are saved about half a second after every change, so a player who
  switches servers already has their latest cosmetics on the next one.

## Adding a cosmetic

Add an entry to any `.yml` file in `plugins/BetterCosmetics/cosmetics/`, then run `/bcos reload`:

```yaml
wizard_hat:
  slot: HELMET
  name: "<light_purple>Wizard Hat"
  description: ["<gray>Smells of old books."]
  item:
    material: PAPER
    item-model: "mypack:wizard_hat"   # 1.21.4+ item model from your resource pack
```

Every option is described at the top of [`cosmetics/starter.yml`](defaults/cosmetics/starter.yml), [`cosmetics/pets.yml`](defaults/cosmetics/pets.yml),
[`cosmetics/weapons.yml`](defaults/cosmetics/weapons.yml), [`cosmetics/trails.yml`](defaults/cosmetics/trails.yml) and [`menus/hats.yml`](defaults/menus/hats.yml).

### Subcategories

Group cosmetics by theme inside a menu, for example category **Hats**, subcategory **Summer hats**. Each
subcategory is a tab in the top row of the menu, with its own pages:

```yaml
straw_hat:
  slot: HELMET
  subcategory: summer_hats
  item:
    material: LEATHER_HELMET
```

That is all it needs: the tab is named "Summer hats" and uses its first cosmetic as the icon. Set a
name, icon and order in [`subcategories.yml`](defaults/subcategories.yml). The "All" tab comes first and also holds cosmetics
without a subcategory. When there are more tabs than room, the last slot opens the next ones. Tabs use
slots 1-7 (never one taken by a button); change that with `subcategory-slots` under `cosmetics` in a
menu file, or `[]` for no tabs. Open a tab directly with `[MENU] hats:summer_hats` or
`/bcos menu hats:summer_hats`, and show its name in a menu title with `<subcategory>`.

### Chat tags

```yaml
legend_tag:
  slot: TAG
  name: "<gold>Legend"
  tag: "<dark_gray>[<gradient:#ffd166:#ff7b00>LEGEND</gradient>]"   # MiniMessage, or & codes
```

Examples are in [`cosmetics/tags.yml`](defaults/cosmetics/tags.yml). Players pick one in `/bcos menu tags` and unlock them like any cosmetic. Install PlaceholderAPI and put
`%bettercosmetics_tags%` in your chat plugin's format, right before the player's name. Chat plugins
that use MiniMessage need `%bettercosmetics_tags_minimessage%` instead. The placeholder is empty for
players without a tag and for players who used `/bcos hide`. `tags.format` in `config.yml` sets what goes
around a tag, and `tags.enabled: false` turns tags off.

**Nexo images:** put the glyph in the tag, alone or with text. `%nexo_settler%` and `<shift:4>` work too:

```yaml
settler_tag:
  slot: TAG
  name: "<gray>Settler"
  tag: "<glyph:settler>"
```

The tags menu and `%bettercosmetics_tags_minimessage%` contain the finished image. Color codes cannot
carry a font, so for a glyph outside the `minecraft:default` font `%bettercosmetics_tags%` contains
`<glyph:settler>`, which Nexo draws when the message is sent. That needs chat turned on under
`Plugin.formatting` in Nexo's `settings.yml`, and the player needs the glyph's permission
(`nexo.glyphs.settler` by default). `%bettercosmetics_tags_plain%` shows the glyph's id as a word.

### Fishing rods

Fishing rod skins (`slot: FISHING_ROD`, examples in [`cosmetics/fishing_rods.yml`](defaults/cosmetics/fishing_rods.yml)) have their own menu,
`/bcos menu fishing_rods`, and are on by default;
`cosmetics.fishing-rod-skins: false` turns them off. Keep `material: FISHING_ROD` and change the look with
`item-model` or `model-data`, or the game draws the line from the wrong hand.

### Backpacks

```yaml
ender_pack:
  slot: BACKPACK
  name: "<dark_aqua>Ender Pack"
  scale: 0.6
  offset: [0.0, -0.75, -0.32]   # [right, up, forward] in blocks, from the top of the head
  rotation: 180                 # degrees around the vertical axis
  show-to-owner: true           # optional, overrides backpack.show-to-owner
  item:
    material: ENDER_CHEST
```

- `offset`: `-0.75` puts the backpack in the middle of the back; more negative moves it lower.
  `-0.32` puts it behind the player; more negative moves it further back.
- `rotation`: plain vanilla items default to `180`, so a chest's latch or an ender chest's lock faces
  out. Custom models (`nexo:`, `oraxen:`, `itemsadder:`, `craftengine:`, `model-data`, `item-model`,
  `skull-texture`) default to `0`, since they are made to be worn as they are.
- `backpack.hide-in-first-person` in `config.yml` (default `true`) shows players their own backpack in
  third person only, so a big one does not block their view. It can still show while looking well up.
- `backpack.gap` in `config.yml` (default `0.12`) pushes every backpack that much further back, on top
  of its own offset, so it never sinks into armor.

All three scale with the player's scale attribute. After `/bcos reload`, take a backpack off and put
it back on if it has not moved.

## Custom item plugins

Items from **Nexo**, **Oraxen**, **ItemsAdder** and **CraftEngine** can be used wherever an item is
configured: in a cosmetic's `item` or `icon`, or in a menu button. Write the plugin's item id
as the `material`:

| Plugin | `material:` |
|---|---|
| Nexo | `nexo:<item id>` |
| Oraxen | `oraxen:<item id>` |
| ItemsAdder | `itemsadder:<namespace>:<id>` (or `ia:...`) |
| CraftEngine | `craftengine:<namespace>:<id>` (or `ce:...`) |

```yaml
crystal_crown:
  slot: HELMET
  name: "<aqua>Crystal Crown"
  item:
    material: "nexo:crystal_crown"
```

The item comes from that plugin with its model and data. Any `name`, `lore`, `color`, `glow` and
similar keys you add are applied on top. These plugins finish loading their items after the
server starts. Until then such cosmetics show a barrier, and BetterCosmetics reloads by itself
once the items are ready, including after a Nexo, Oraxen, ItemsAdder or CraftEngine reload. All
four plugins are optional: without them, nothing changes. Built and checked against Nexo 1.31.0,
Oraxen 1.222.1, ItemsAdder API 3.6.3 and CraftEngine 26.11. A version with a different API is
reported in the console and skipped, and the plugin keeps running.

Custom armor from these plugins keeps its own look when worn. Much of it is built on a vanilla base,
such as a netherite chestplate, with its own model or armor texture, so armor and hand cosmetics are not
drawn over custom items (`cosmetics.keep-custom-items: true`). Set it to `false` to let them cover
custom items too.

Weapon skins do cover custom weapons: a sword skin shows on any custom item whose `material` is a sword.
Set `cosmetics.keep-custom-weapons: true` to let custom weapons and fishing rods keep their own look.
A custom weapon made from another material, such as `PAPER` or `STICK`, gets no skin.

## Animated pets (ModelEngine and BetterModel)

A pet can be an animated model instead of an item. Install
[BetterModel](https://modrinth.com/plugin/bettermodel) (free) or ModelEngine, put your Blockbench model
in it, and name the model in the pet. MythicMobs is not needed:

```yaml
dragon_pet:
  slot: PET
  name: "<red>Baby Dragon"
  model: "modelengine:baby_dragon"   # or bettermodel:baby_dragon
  animations:                        # only if they have other names
    idle: idle
    walk: walk
  scale: 1.0
  nametag: "<gold><player>'s Dragon"
  nametag-height: 1.5
  item:                              # the menu icon
    material: DRAGON_HEAD
```

The pet plays `idle` while resting and `walk` while moving. BetterCosmetics still does the following,
turning and hiding, and the pet has no hitbox. If the plugin or model is missing, the console says so
and the pet shows its `item`. After a model reload the pets update by themselves.

Only pets can be animated models, they cannot be ridden, and dyes do not color them. Built against
ModelEngine R4.0.9 to R4.2.0 and BetterModel 2.2.0 to 3.8.0. Both are optional.

## PlaceholderAPI

`%bettercosmetics_equipped_<slot>%`, `%bettercosmetics_equipped_name_<slot>%`,
`%bettercosmetics_wearing_<id>%`, `%bettercosmetics_unlocked_<id>%`,
`%bettercosmetics_tags%` in your chat plugin's format, right before the player's name. Chat plugins
`%bettercosmetics_hidden%`, `%bettercosmetics_unlocked_count%`, `%bettercosmetics_total_count%`.

## API

Add the BetterCosmetics jar to your plugin as a `compileOnly` dependency, and `BetterCosmetics` to
`depend` or `softdepend` in your `plugin.yml`. The API is in `studio.zapzaf.bettercosmetics.api`.

```java
Cosmetic hat = BetterCosmeticsAPI.getCosmetic("royal_crown");
BetterCosmeticsAPI.equip(player, hat, null);
BetterCosmeticsAPI.setHiddenByPlugin(player, true); // e.g. during a minigame
```

`CosmeticEquipEvent` and `CosmeticUnequipEvent` can be cancelled, and the equip event can change
the color.

## Known limits

- When a weapon changes (switching hotbar slot, losing durability), the real weapon can show for one
  tick before the skin is put back.
- In creative, players see their own real weapon instead of its skin, and never their own `MAINHAND`
  cosmetic: the game writes a main-hand item into whichever hotbar slot is selected, and a creative
  client reports that back to the server as real.
- A panel or button beside the player's own inventory is not possible from a plugin: that screen is
  drawn by the client alone. Open the menu with `/cosmetics` (or an item, NPC or menu that runs it).
- In creative, players see their own equipment cosmetics only over empty slots: a creative client
  writes its inventory back to the server, so a fake item over a real one could erase it. Display
  items are tagged, and the plugin refuses or deletes any copy that leaks into a real inventory.
  Turn creative self-view off with `cosmetics.show-own-equipment-in-creative: false`.
- Backpacks, balloons and pets are real but non-persistent entities. They are tagged, protected from
  damage and interaction, and any left behind are removed on startup and on chunk load.

## Updating

Replace the jar and restart. Your files are brought up to date by themselves, at startup and on
`/bcos reload`:

- `config.yml` and `messages.yml` get the options they are missing, with their comments.
- New example files are added, and `menus/main.yml` gets the buttons of new features. Each is added once, in a free slot, so a button you remove stays removed.
- Default menus and sample cosmetics that are missing are put back. To keep samples you deleted away, set
  `restore-default-files: false` in `config.yml`.
- Small mistakes are repaired: tabs, and numbers or true/false in quotes. Anything else is reported in
  the console with the file and line, and the file is left alone.

Your own values, comments and layout are not changed, and texts you already have in `messages.yml` keep
their wording. Before a file is changed, the old one is copied to `backups/`. Set `update-files: false` in
`config.yml` to turn this off.

The plugin checks for a newer version every 6 hours (`update-checker` in `config.yml`). When one is
out, the console says so, and players with `bettercosmetics.update-notify` (ops by default) get a
message with the download link when they join. The newest version comes from the
[Spigot page](https://www.spigotmc.org/resources/bettercosmetics.141472/).

## Support

Ask questions, suggest features and report bugs on [Discord](https://discord.gg/uEtWwAy9GY). When
reporting a bug, include your server version, the BetterCosmetics version and any errors from the
console.
