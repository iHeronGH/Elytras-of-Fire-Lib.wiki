Elytras of Fire comes with 2 loot tables:

---

# Commands

## Ricardo

**`ricardo.json`** is a loot table that creates a poisonous potato named Ricardo the Error Potato. He's a cute little guy with big, round eyes, a well-kept mustache, and a black-as-coals top hat! Ricardo is meant to be a bug item; if Ricardo is accidentally — or on purpose — given to a player, he lets them know to submit a bug report.

```text
📦 eoflib:loot_tables
└ 📁 commands
  └ 📄 ricardo.json
```

---

# Blocks

## Shulker Box

**`shulker_box.json`** is a loot table that manipulates shulkers to drop their contents when an item with specific NBT is used to break it. Use the **`/loot mine`** command or any item that has the **`{items: 1b}`** tag to obtain only the contents of the shulker box.

```text
📦 minecraft:loot_tables
└ 📁 blocks
  └ 📄 shulker_box.json
```