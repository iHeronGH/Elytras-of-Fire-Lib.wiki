Elytras of Fire Lib comes with 9 advancements.

---

# Ability Used

**`ability_used.json`** is an advancement that is rewarded to players who have right-clicked their ability item — not necessarily activating said ability, but solely using the item. **`ability_used.json`** can be hooked into by adding your functions to your datapack's **`eoflib:reset/abilities.json`** function tag. Note that functions triggered via this advancement will activate one game tick after this advancement is rewarded to properly reset used abilities. **Do not overwrite/add the file to Elytras of Fire Lib.**

```text
📦 eoflib:advancements
└ 📄 ability_used.json
```

---

# Death

**`death.json`** is an advancement that is rewarded to players who have died. **`death.json`** can be hooked into by setting this advancement as a parent to any other advancement you'd like, or by adding your functions to your datapack's **`eoflib:tags/functions/death.json`** function tag. **Do not overwrite/add the file to Elytras of Fire Lib.**

```json
{
  "parent": "eoflib:death",
  ...
}
```
```text
📦 eoflib:advancements
└ 📄 death.json
```

---

# Dragon

**`dragon.json`** is an advancement that is rewarded under either of the following conditions: when a player joins a team that is recognised by any datapack as an Elytras of Fire team, or when a player is given a tag matching the name of an Elytras of Fire team. **`dragon.json`** can be hooked into by setting this advancement as a parent to any other advancement you'd like. **Do not overwrite/add the file to Elytras of Fire Lib.**

```json
{
  "parent": "eoflib:dragon",
  ...
}
```

```text
📦 eoflib:advancements
└ 📄 dragon.json
```

---

# Ignited

**`ignited.json`** is an advancement that is rewarded when a player is damaged by fire. **`ignited.json`** can be hooked into by setting this advancement as a parent to any other advancement you'd like. **Do not overwrite/add the file to Elytras of Fire Lib.**

```json
{
  "parent": "eoflib:ignited",
  ...
}
```

```text
📦 eoflib:advancements
└ 📄 ignited.json
```

---

# New ID

**`new_id.json`** is an advancement that is rewarded to players who have joined the server for the first time since the datapack's loading. It assigns every player a unique score that can be used to distinguish between players, separate ability users from targets, and so on. **`new_id.json`** can be hooked into by adding your functions to your datapack's **`eoflib:tags/functions/new_id.json`** function tag. **Do not overwrite/add the file to Elytras of Fire Lib.**

```json
{
  "replace": false,
  "values": [
    "namespace:function/path/here",
    ...
  ]
}
```

```text
📦 eoflib:advancements
└ 📄 new_id.json
```

---

# Rejoin

**`rejoin.json`** is an advancement that is activated when a player rejoins the world or server. Most commonly, this is used to reactivate schedules that require players present on the server such as tribe effects and passive abilities. **`rejoin.json`** can be hooked into by adding your functions to your datapack's **`eoflib:tags/functions/rejoin.json`** function tag. **Do not overwrite/add the file to Elytras of Fire Lib.**

```json
{
  "replace": false,
  "values": [
    "namespace:function/path/here",
    ...
  ]
}
```

```text
📦 eoflib:advancements
└ 📄 rejoin.json
```

---

# Ricardo Report

**`ricardo_report.json`** is an advancement used by this library to detect if something has gone horribly wrong. It handles the event in which a player either throws or eats Ricardo the Error potato, sending the player a bug report form in chat along with the opportunity to bid Ricardo farewell.

```text
📦 eoflib:advancements
└ 📄 ricardo_report.json
```

---

# Root

**`root.json`** is an advancement that is rewarded to players who have joined the server for the first time since the datapack's loading. It is simply used to detect that the datapack has loaded. **Do not overwrite/add the file to Elytras of Fire Lib.**

```json
{
  "parent": "eoflib:root",
  ...
}
```

```text
📦 eoflib:advancements
└ 📄 root.json
```

---

# Trigger

**`trigger.json`** is an advancement that is rewarded to players who have triggered certain scoreboard events.

```text
📦 eoflib:advancements
└ 📄 trigger.json
```