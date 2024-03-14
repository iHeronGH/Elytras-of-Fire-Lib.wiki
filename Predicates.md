Elytras of Fire Lib comes with many predicates for other DLCs to hook into:

---

# Abilities

Predicates located here deal with determining whether a player has used an ability item (these do NOT check if a player has *activated* an ability item, only if they have right-clicked one). By default, 3 files are included, each checking for use on either the primary, secondary, or tertiary ability.

[**`primary_used.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/abilities/primary_used.json) checks if a player has used their primary ability.

[**`secondary_used.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/abilities/secondary_used.json) checks if a player has used their secondary ability.

[**`tertiary_used.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/abilities/tertiary_used.json) checks if a player has used their tertiary ability.

```text
📦 eoflib:predicates
└ 📁 abilities
  ├ 📄 primary_used.json
  ├ 📄 secondary_used.json
  └ 📄 tertiary_used.json
```

---

# Damage

Predicates here check for damage conditions on entities, such as if an entity is on fire or has recently been damaged. By default, 2 files are included.

[**`on_fire.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/damage/on_fire.json) checks if an entity is on fire.

[**`recent.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/damage/recent.json) checks if an entity was hit during the same tick as the check.

```text
📦 eoflib:predicates
└ 📁 damage
  ├ 📄 on_fire.json
  └ 📄 recent.json
```

---

# Entities

Predicates here check entities to classify them by whether or not they can be affected by passive or active abilities. By default, 2 files are included.

[**`affected.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/entities/affected.json) checks if an entity is able to accept passive or active ability effects.

[**`unaffected.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/entities/unaffected.json) checks if an entity is unable to accept passive or active ability effects.

```text
📦 eoflib:predicates
└ 📁 damage
  ├ 📄 on_fire.json
  └ 📄 recent.json
```

---

# Inventory

Predicates located here deal with inventory checking. By default, 12 files are included.

## Hotbar

Predicates located here deal with checking hotbar slots. By default, 9 files are included, each one checking if each individual slot of the hotbar is unoccupied.

```text
📦 eoflib:predicates
└ 📁 inventory
  └ 📁 hotbar
    ├ 📄 slot_0_empty.json
    ├ 📄 slot_1_empty.json
    ├ 📄 slot_2_empty.json
    ├ 📄 slot_3_empty.json
    ├ 📄 slot_4_empty.json
    ├ 📄 slot_5_empty.json
    ├ 📄 slot_6_empty.json
    ├ 📄 slot_7_empty.json
    └ 📄 slot_8_empty.json
```

## Mainhand

Predicates located here deal with mainhand checking. By default, 3 files are included, each checking whether a player is holding either a primary, secondary, or tertiary ability in their mainhand.

```text
📦 eoflib:predicates
└ 📁 mainhand
  └ 📁 ability
    ├ 📄 primary.json
    ├ 📄 secondary.json
    └ 📄 tertiary.json
```

---

# Location

Predicates located here deal with location checking. By default, 2 files are included.

[**`submerged_in_water.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/location/submerged_in_water.json) checks for players that are completely encompassed in water (or waterlogged blocks).

[**`water.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/location/water.json) checks for players standing on or in water (or waterlogged blocks).

```text
📦 eoflib:predicates
└ 📁 location
  ├ 📄 submerged_in_water.json
  └ 📄 water.json
```

---

# Movement

Predicates located here deal with movement checking. By default, 6 files are included, each checking for general and player-specific movement types.

[**`elytra_flight.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/elytra_flight.json) checks for players that have their elytra actively in use.

[**`ground_sneak.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/ground_sneak.json) checks for players that are both sneaking and making contact with the ground.

[**`on_ground.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/on_ground.json) checks for players that are making contact with the ground.

[**`sneak.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/sneak.json) checks for players that are sneaking.

[**`sprint.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/sprint.json) checks for players that are [sprinting](https://minecraft.wiki/w/Sprinting#Activating).

[**`swim.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/swim.json) checks for players that are [swimming](https://minecraft.wiki/w/Swimming#Control).

```text
📦 eoflib:predicates
└ 📁 movement
  ├ 📄 elytra_flight.json
  ├ 📄 ground_sneak.json
  ├ 📄 on_ground.json
  ├ 📄 sneak.json
  ├ 📄 sprint.json
  └ 📄 swim.json
```

---

# Settings

Predicates located here deal with resolving settings set by administrators. By default, 12 files are included.

## Admin Settings

Predicates located here deal with resolving Admin Settings. By default, 10 files are included, each resolving how their respective Admin Settings are configured.

```text
📦 eoflib:predicates
└ 📁 settings
  └ 📁 admin
    ├ 📄 ability_timer.json
    ├ 📄 allow_abilities.json
    ├ 📄 allow_attributes.json
    ├ 📄 allow_pvp.json
    ├ 📄 allow_range_display.json
    ├ 📄 cooldown_bypass.json
    ├ 📄 custom_deaths.json
    ├ 📄 destructive_abilities.json
    ├ 📄 friendly_fire.json
    └ 📄 save_settings.json
```

---

## Uninstall Settings

Predicates located here deal with resolving Uninstall Settings. By default, 5 files are included, each resolving how their respective Uninstall Settings are configured.

```text
📦 eoflib:predicates
└ 📁 settings
  └ 📁 uninstall
    ├ 📄 bossbars.json
    ├ 📄 forceloads.json
    ├ 📄 scoreboards.json
    ├ 📄 storages.json
    └ 📄 teams.json
```

---

# Tribes

Predicates located here deal with tribe checking. By default, only 1 file is included.

[**`dragon.json`**](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/tribes/dragon.json) simply determines whether a player is a part of a team recognised as an Elytras of Fire tribe.

```text
📦 eoflib:predicates
└ 📁 tribes
  └ 📄 dragon.json
```