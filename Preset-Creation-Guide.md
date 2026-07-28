# 1. Quick Start (TL;DR)

1. Create a folder for your mod:  
   Data/SKSE/Plugins/DAF/animData/MyMod/
2. Put a JSON file inside (example: MyFile.json)
3. Minimal example:

```json
{
  "priority": 10,
  "events": [5],
  "animations": ["MyPickupIdle"],
  "forms": ["IronSword"]
}
```

Meaning:  
- events: [5] → ItemPickup  
- forms: ["IronSword"] → the item (ID) you’re targeting  
- animations: ["MyPickupIdle"] → animation event name to send (see Important note below)  
- priority: lower numbers override higher numbers

Launch the game → log should show the folder and file were found.

---
> ⚠️⚠️⚠️ Important ⚠️⚠️⚠️  
> Idles (TESIdleForm/IDLE) are currently disabled. Please use animation event names.

---

# 2. Folder Rules

| Rule | Meaning |
|------|---------|
| Base path | Data/SKSE/Plugins/DAF/animData/ |
| Must be inside a subfolder | animData/MyMod/MyFile.json |
| No nested folders | animData/MyMod/Sub/… (ignored) |
| No JSON directly in animData root | Ignored |
| Folder naming | Keep it simple (letters, numbers, underscores) |
| Special characters are skipped | Folders with any of these characters are skipped and warned: `! @ # $ % ^ & * ( ) [ ] { } ; : ' " \ | , . < > / ?` |

Use one folder per mod/author.

---

# 3. One File = One Definition

Each JSON file describes exactly one animation setup.  
No arrays of multiple definitions. Just plain key/value pairs.

---

# 4. Supported Keys

| Key | Required? | Type | Negation | What It Does |
|-----|-----------|------|----------|--------------|
| `priority` | No; default `0` | `integer` | No | Lower numbers win when multiple presets match |
| `events` | Yes | `integer[]` or `string` | No | Uses built-in event numbers `1–28` or one custom event name |
| `animations` | Yes | `string[]` | No | Animation events played in order |
| `durations` | No | `integer[]` | No | Sets each animation's duration in milliseconds by matching array position |
| `forms` | No | `string[]` | Yes | Uses IDs to filter the Form supplied by the event |
| `form_types` | No | `integer[]` or `string[]` | Names only | Filters by numeric or named Form types; do not mix both types |
| `keywords` | No | `string[]` | Yes | Uses IDs to filter keywords on the supplied Form |
| `actors` | No | `integer[]` or `string[]` | String IDs only | Uses IDs to filter the Actor; do not mix both types |
| `locations` | No | `string[]` | Yes | Uses IDs to filter the Actor's current Location |
| `actor_keywords` | No | `string[]` | Yes | Uses IDs to filter keywords on the Actor's base NPC |
| `conditions` | No | `string[]` | Yes | Uses Perk IDs whose conditions are evaluated with the Actor and event Form |
| `attach_node` | No | `string` | No | The node in the Animation Object's NIF where the event Form's 3D model is attached |
| `delay` | No | `boolean` or `integer` | No | `true` uses total durations; a positive integer sets milliseconds; otherwise no delay |

Notes on values and negation:
- For string-based lists (forms, form_types when using names, keywords, actors when using names, locations, actor_keywords, conditions), prefix a token with `!` to exclude it.
- Numeric-only lists (actors as numeric IDs, form_types as numbers) are include-only.

About delay:
- `"delay": true` → returns sum of non‑zero durations (or 0 if none)  
- `"delay": 30` → custom override by 30
- Omit if not needed

This feature will delay the action associated with the event (pick up, open menu, etc.) by the specified duration.

> ⚠️ The delay feature is currently disabled on menu exit events.  
> Contact the mod author if you need this feature.

---

# 5. IDs (Very Important)

Any field that talks about “ID” can use ANY of these styles:

1. Plugin‑local ID (load‑order safe):  
   0x01ABCDEF~MyPlugin.esp

2. Full ID (8 hex digits):  
   00012EB7

3. Editor name (the name shown in tools like xEdit / CK):  
   IronSword

4. Group name (for “forms” only, using a [Form Groups](https://github.com/QTR-Modding/CLibUtilsQTR/wiki/Form-Groups) file):  
   CommonSwords

You can mix them in the same list.  
If something can’t be resolved, a log warning is shown.  
Animation entries are used as animation event names (idles are currently disabled).

**<u>Implementation detail:</u>**

When the game supplies a reference (e.g., picking up a placed reference), DAF matches `forms`, `keywords`, and `form_types` against the reference’s base object automatically.

The event table below shows which Actor and Form each built-in event supplies. 
The Actor is the reference that plays the animation. 
The Form is the related object used by form filters. 
See section 8 for the exact matching rules.

Any unresolved named filter token, e.g., the form you give does not exist, the entire preset file will be skipped, which will write an error to `DynamicAnimationFrameworkSE.log`.
Empty [form groups](https://github.com/QTR-Modding/CLibUtilsQTR/wiki/Form-Groups) and invalid form or event-type values are also rejected. The log identifies the problem and file.

---

# 6. Events (Built‑In & Custom)

You can declare:
- A list of built‑in event numbers, OR
- Use a custom event name when a mod registers/sends its own event via the API with that name.

| Number | Event | Actor | Form |
|--------|-------|-------|------|
| 1 | Activate | Activating actor | Activated reference |
| 2 | ItemAdd | Actor receiving the item | Added item |
| 3 | ItemRemove | Actor losing the item | Removed item |
| 4 | ItemDrop | Actor dropping the item | Dropped item |
| 5 | ItemPickup | Actor picking up the item | Picked-up reference |
| 6 | Equip | Actor equipping the item | Equipped item |
| 7 | Unequip | Actor unequipping the item | Unequipped item |
| 8 | Buy | Buying actor | Bought item |
| 9 | Sell | Selling actor | Sold item |
| 10 | MenuOpenInventory | Player | — |
| 11 | MenuCloseInventory | Player | — |
| 12 | MenuHoverInventory | Item owner | Hovered item |
| 13 | MenuOpenContainer | Player | — |
| 14 | MenuCloseContainer | Player | — |
| 15 | MenuHoverContainer | Item owner | Hovered item |
| 16 | MenuOpenMagic | Player | — |
| 17 | MenuCloseMagic | Player | — |
| 18 | MenuOpenBarter | Player | — |
| 19 | MenuCloseBarter | Player | — |
| 20 | MenuHoverBarter | Item owner | Hovered item |
| 21 | MenuOpenFavorites | Player | — |
| 22 | MenuCloseFavorites | Player | — |
| 23 | MenuOpenMap | Player | — |
| 24 | MenuCloseMap | Player | — |
| 25 | MenuOpenJournal | Player | — |
| 26 | MenuCloseJournal | Player | — |
| 27 | MagicEffectCast | Effect caster | Magic Effect (MGEF) |
| 28 | MagicEffectTarget | Effect target | Magic Effect (MGEF) |

For a custom event, the plugin sending the event supplies the Actor and Form through the API.

Examples:
```json
"events": [5,6]
"events": "MyMod_CustomOpen"
```

---

# 7. Animation Chains

Example:
```json
"animations": ["MyIdleStart","MyModAnimSwing","MyIdleLoop"],
"durations":  [0,             1000,              2500]
```

Rules:
- durations line up with animations by index.
- Leave durations out entirely if you don’t care about timing.
- Each animation entry is treated as an animation event name (idles disabled).

Simple:
```json
"animations": ["MyPickupIdle"]
```

Mixed IDs (for animations list, these will still be treated as event names until idle support returns):
```json
"animations": ["000F2CA3","0x01234567~MyPlugin.esp","MyRawEventName"]
```

---

# 8. Filters (Optional)

If you skip filters, the definition applies broadly (just the event is checked).

| Filter | Purpose | Negation (`!`) |
|--------|---------|----------------|
| forms | Restrict to specific item IDs or groups | Yes (strings) |
| form_types | Restrict by numeric or named form types | Yes for names |
| keywords | Item must have any of these keywords | Yes |
| actors | Only/except these actors | Yes for strings |
| actor_keywords | Actor must have any of these keywords | Yes |
| locations | Only/except these locations | Yes |
| conditions | Perk-based checks evaluated on (actor, targetRef) | Yes |

Details:
- “Any” semantics for keywords and locations (one match is enough).
- Exclusion wins: if a token is excluded and matches, the definition is skipped.
- For `conditions`, each token is a perk. Include list requires at least one perk to evaluate true; if any excluded perk evaluates true, the definition is skipped.
> ⚠️ The actor does **not** have to have the perk.

Form Groups live in:  
Data/SKSE/Plugins/DAF/formGroups  
Documentation: [Form Groups](https://github.com/QTR-Modding/CLibUtilsQTR/wiki/Form-Groups)

What each filter checks:

| Filter | Checked Against |
|--------|-----------------|
| actors | The Actor reference |
| actor_keywords | The Actor's base NPC record |
| locations | The Actor's current Location |
| forms | The Form, or its base record if the event supplied a reference |
| form_types | The type of the Form, or the type of its base record if the event supplied a reference |
| keywords | Keywords on the Form, or on its base record if the event supplied a reference |
| conditions | Perk conditions evaluated with the Actor as Subject and the original Form reference as Target, when available |

- (Dynamic/FFXXXXXX) Keywords available at runtime through KID/SPID can be referenced by Editor ID in `keywords` and `actor_keywords`.
- A Form-dependent include filter cannot match an event whose Form column is `—`.
---

# 9. Priority (Lower Number = Stronger)

DAF sorts matches by ascending priority and picks the first.  
Lower = overrides higher.

Avoid using the same priority for definitions that might clash.

---

# 10. Examples

Minimal:
```json
{
  "priority": 10,
  "events": [5],
  "animations": ["MyPickupIdle"],
  "forms": ["IronSword"]
}
```

Multiple events:
```json
{
  "priority": 25,
  "events": [6,7],
  "animations": ["MyMod_Draw","MyMod_Settle"],
  "durations": [20,40],
  "keywords": ["WeapTypeSword"]
}
```

Custom event:
```json
{
  "priority": 5,
  "events": "MyMod_Inspect",
  "animations": ["MyMod_InspectPose"]
}
```

Negation:
```json
{
  "priority": 12,
  "events": [5],
  "animations": ["MyPickupEvent"],
  "keywords": ["WeapTypeSword", "!WeapTypeDagger"],
  "forms": ["!Gold001"],
  "form_types": ["Weapon", "!Armor"],
  "actors": ["!Bandit01"],
  "locations": ["!SovngardeLocation"]
}
```

Conditions:
```json
{
  "priority": 8,
  "events": [6],
  "animations": ["MyMod_Draw"],
  "conditions": ["Armsman00", "!Stealth00"]
}
```

Layered naming strategy:
```
animData/MyMod/
  05_ItemSpecific.json
  20_WeaponType.json
  60_GenericFallback.json
```

Mixed ID styles:
```json
{
  "priority": 8,
  "events": [6],
  "animations": [
    "MyMod_Draw",
    "00012EB7",
    "0x01ABCDEF~MyPlugin.esp"
  ],
  "forms": [
    "IronSword",
    "00012EB7",
    "0x01ABCDEF~MyPlugin.esp"
  ]
}
```

---

# 11. Naming Tips

| Thing | Tip | Example |
|-------|-----|---------|
| Folder | Use mod or author name | MyMod |
| File | <priority>_<topic>.json | 05_IronSword.json |
| Custom event | Prefix with mod name | MyMod_Inspect |
| Animation names | Consistent prefix | MyMod_Draw |

---

# 12. Troubleshooting

| Problem | Why | Fix |
|---------|-----|-----|
| File ignored | Wrong folder level | Place in animData/MyMod/ |
| Folder skipped | Special characters in folder name | Use letters, numbers, underscores only |
| Not listed in log | Wrong extension | Must be .json |
| Animation not playing | Filters too strict / wrong event | Temporarily remove filters & test |
| ID not found | Typo or format issue | Re-check IDs |
| Wrong definition chosen | Priority misunderstanding | Lower number wins |
| delay true returns 0 | All durations are 0 | Use a number or add durations |
| Custom event unused | Not triggered | Other mod must send it |
| Nothing happens on pickup/activate | Target ref disabled/deleted | Ensure the reference is valid/alive |

---

# 13. Pre-Test Checklist

- [ ] File is in animData/MyMod/ (one folder deep)
- [ ] Folder name contains only letters/numbers/underscores (no special chars)
- [ ] events set (numbers or one custom name)
- [ ] animations list not empty
- [ ] durations (if present) match animations count
- [ ] IDs valid where used
- [ ] priority chosen (lower = stronger)
- [ ] delay correct (or omitted)
- [ ] Only ONE custom event string if using custom event

---

# 14. Starter Templates

Standard:
```json
{
  "priority": 20,
  "events": [EVENT_NUMBER],
  "animations": ["YourAnimEventName"],
  "forms": ["IronSword"]
}
```

Custom event:
```json
{
  "priority": 10,
  "events": "MyMod_CustomEvent",
  "animations": ["MyMod_CustomAnim"]
}
```

---

Happy animating!