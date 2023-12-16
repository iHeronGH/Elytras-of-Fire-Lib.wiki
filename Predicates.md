Elytras of Fire Lib comes with many predicates for other DLCs to hook into:

---

# [Abilities](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/abilities)

Predicates located here deal with determining whether a player has used an ability item (these do NOT check if a player has *activated* an ability item, only if they have right-clicked one). By default, 3 files are included, each checking for use on either the primary, secondary, or tertiary ability.

## [Primary Used](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/abilities/primary_used.json)

**`primary_used.json`** determines whether a player has used their primary ability item.

```text
📦 eoflib:predicates
└ 📁 abilities
  └ 📄 primary_used.json
```

## [Secondary Used](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/abilities/secondary_used.json)

**`secondary_used.json`** determines whether a player has used their secondary ability item.

```text
📦 eoflib:predicates
└ 📁 abilities
  └ 📄 secondary_used.json
```

## [Tertiary Used](https://github.com/iHeronGH/Elytras-of-Fire-Lib/blob/main/EoFLib%20v1.0.0/data/eoflib/predicates/abilities/tertiary_used.json)

**`tertiary_used.json`** determines whether a player has used their tertiary ability item.

```text
📦 eoflib:predicates
└ 📁 abilities
  └ 📄 tertiary_used.json
```

---

# Damage

Predicates here check for damage conditions on entities, such as if an entity is on fire or has recently been damaged. By default, 2 files are included.

## On Fire

**`on_fire.json`** checks if an entity is on fire.

```text
📦 eoflib:predicates
└ 📁 damage
  └ 📄 on_fire.json
```

## Recent

**`recent.json`** checks if an entity was hit during the same tick as the check.

```text
📦 eoflib:predicates
└ 📁 damage
  └ 📄 recent.json
```

---

# [Inventory](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/inventory)

Predicates located here deal with inventory checking. By default, 9 files are included, each checking a specific hotbar slot to see if it is unoccupied.

```text
📦 eoflib:predicates
└ 📁 inventory
  └ 📁 empty
    ├ 📄 slot_0.json
    ├ 📄 slot_1.json
    ├ 📄 slot_2.json
    ├ 📄 slot_3.json
    ├ 📄 slot_4.json
    ├ 📄 slot_5.json
    ├ 📄 slot_6.json
    ├ 📄 slot_7.json
    └ 📄 slot_8.json
```

---

# [Location](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/location)

Predicates located here deal with location checking. By default, 2 files are included.

## [Submerged in Water](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/location/submerged_in_water.json)

**`submerged_in_water.json`** checks for players that are completely encompassed in water (or waterlogged blocks).

```text
📦 eoflib:predicates
└ 📁 location
  └ 📄 submerged_in_water.json
```

## [Water](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/location/water.json)

**`water.json`** checks for players standing on or in water (or waterlogged blocks).

```text
📦 eoflib:predicates
└ 📁 location
  └ 📄 water.json
```

---

# [Mainhand](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/mainhand)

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

# [Movement](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement)

Predicates located here deal with movement checking. By default, 6 files are included, each checking for general and player-specific movement types.

## [Elytra Flight](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/elytra_flight.json)

**`elytra_flight.json`** checks for players that have their elytra actively in use.

```text
📦 eoflib:predicates
└ 📁 movement
  └ 📄 elytra_flight.json
```

## [Ground Sneak](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/ground_sneak.json)

**`ground_sneak.json`** checks for players that are both sneaking and making contact with the ground.

```text
📦 eoflib:predicates
└ 📁 movement
  └ 📄 ground_sneak.json
```

## [On Ground](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/on_ground.json)

**`on_ground.json`** checks for players that are making contact with the ground.

```text
📦 eoflib:predicates
└ 📁 movement
  └ 📄 on_ground.json
```

## [Sneak](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/sneak.json)

**`sneak.json`** checks for players that are sneaking.

```text
📦 eoflib:predicates
└ 📁 movement
  └ 📄 sneak.json
```

## [Sprint](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/sprint.json)

**`sprint.json`** checks for players that are [sprinting](https://minecraft.wiki/w/Sprinting#Activating).

```text
📦 eoflib:predicates
└ 📁 movement
  └ 📄 sprint.json
```

## [Swim](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/movement/swim.json)

**`swim.json`** checks for players that are [swimming](https://minecraft.wiki/w/Swimming#Control).

```text
📦 eoflib:predicates
└ 📁 movement
  └ 📄 swim.json
```

---

# [Settings](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/settings)

Predicates located here deal with resolving settings set by administrators. By default, 12 files are included.

## [Admin Settings](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/settings/admin)

Predicates located here deal with resolving Admin Settings. By default, 8 files are included, each resolving how their respective Admin Settings are configured.

```text
📦 eoflib:predicates
└ 📁 settings
  └ 📁 admin
    ├ 📄 ability_timer.json
    ├ 📄 allow_abilities.json
    ├ 📄 allow_attributes.json
    ├ 📄 allow_range_display.json
    ├ 📄 custom_deaths.json
    ├ 📄 destructive_abilities.json
    ├ 📄 friendly_fire.json
    └ 📄 save_settings.json
```

---

## [Uninstall Settings](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/settings/uninstall)

Predicates located here deal with resolving Uninstall Settings. By default, 4 files are included, each resolving how their respective Uninstall Settings are configured.

```text
📦 eoflib:predicates
└ 📁 settings
  └ 📁 uninstall
    ├ 📄 forceloads.json
    ├ 📄 scoreboards.json
    ├ 📄 storages.json
    └ 📄 teams.json
```

---

# [Tribes](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/tribes)

Predicates located here deal with tribe checking. By default, only 1 file is included.

## [Dragon](https://github.com/iHeronGH/Elytras-of-Fire-Lib/tree/main/EoFLib%20v1.0.0/data/eoflib/predicates/tribes/dragon.json)

**`dragon.json`** simply determines whether a player is a part of a team recognised as an Elytras of Fire tribe.

```text
📦 eoflib:predicates
└ 📁 tribes
  └ 📄 dragon.json
```