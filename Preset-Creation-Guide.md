

---

# 1. Quick Start (TL;DR)

1. Create a folder for your mod:  
   Data/SKSE/Plugins/DAF/animData/MyMod/
2. Put a JSON file inside (example: PickupBasic.json)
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
- animations: ["MyPickupIdle"] → idle or animation to play  
- priority: lower numbers override higher numbers

Launch the game → log should show the folder and file were found.

---
> ⚠️⚠️⚠️**Important**⚠️⚠️⚠️<br>
Idles are currently disabled. Please use animation event names.


# 2. Folder Rules

| Rule | Meaning |
|------|---------|
| Base path | Data/SKSE/Plugins/DAF/animData/ |
| Must be inside a subfolder | animData/MyMod/YourFile.json |
| No nested folders | animData/MyMod/Sub/… (ignored) |
| No JSON directly in animData root | Ignored |
| Folder naming | Keep it simple (letters, numbers, underscores) |

Use one folder per mod/author.

---

# 3. One File = One Definition

Each JSON file describes exactly one animation setup.  
No arrays of multiple definitions. Just plain key/value pairs.

---

# 4. Supported Keys (Plain Language)

| Key | Required? | What It Does |
|-----|-----------|--------------|
| priority | No (default 0) | Lower number wins if multiple match |
| events | Yes | List of event numbers OR one custom event name (string) |
| animations | Yes | List of animation entries (idle IDs or animation event names) |
| durations | No | List of animation durations in milliseconds |
| forms | No | Item IDs you want to react to |
| form_types | No | Form types (names or numbers) |
| keywords | No | Item keywords or keyword groups |
| actors | No | Actor IDs you want to restrict to |
| locations | No | Location IDs |
| actor_keywords | No | Keywords the actor must have |
| attach_node | No | A node name to attach item 3D to |
| delay | No | A single number OR true (explained below) |

About delay:
- "delay": true → returns sum of non‑zero durations (or 0 if none)  
- "delay": 30 → custom override by 30
- Omit if not needed

This feature will delay the action associated with the event (pick up, open menu, etc.) by the specified duration.

> ⚠️ The delay feature is currently disabled on menu exit events.<br>
Contact the mod author if you need this feature.

---

# 5. IDs (Very Important)

Any field that talks about “IDs” can use ANY of these styles:

1. Plugin‑local ID (load‑order safe):  
   MyPlugin.esp~0x01ABCDEF

2. Full FormID (8 hex digits):  
   00012EB7

3. EditorID (the name shown in tools like xEdit / CK):  
   IronSword

4. Group name (for “forms” only, if you made a [group file](https://github.com/QTR-Modding/CLibUtilsQTR/wiki/Form-Groups#form-groups-user-quick-guide)):  
   CommonSwords

You can mix them in the same list.  
If something can’t be resolved, a log warning is shown.  
Animations entries are first tried as an Idle ID (using the same rules above). If not found, the string is used as an animation event name.

---

# 6. Events (Built‑In & Custom)
The full list can be found [here](https://github.com/QTR-Modding/DynamicAnimationFrameworkSE/blob/main/include/Presets/PresetInterface.h).
You can declare:
- A list of built‑in event numbers, OR
- Use a custom event name when a mod registers its own event via the API with that name. See [here](https://github.com/QTR-Modding/DynamicAnimationFrameworkSE/wiki/API-Guide#how-event-ids-exist) for more info.

| Number | Event |
|--------|-------|
| 1 | Activate |
| 2 | ItemAdd |
| 3 | ItemRemove |
| 4 | ItemDrop |
| 5 | ItemPickup |
| 6 | Equip |
| 7 | Unequip |
| 8 | Buy |
| 9 | Sell |
| 10 | MenuOpenInventory |
| 11 | MenuCloseInventory |
| 12 | MenuHoverInventory |
| 13 | MenuOpenContainer |
| 14 | MenuCloseContainer |
| 15 | MenuHoverContainer |
| 16 | MenuOpenMagic |
| 17 | MenuCloseMagic |
| 18 | MenuOpenBarter |
| 19 | MenuCloseBarter |
| 20 | MenuHoverBarter |
| 21 | MenuOpenFavorites |
| 22 | MenuCloseFavorites |
| 23 | MenuOpenMap |
| 24 | MenuCloseMap |
| 25 | MenuOpenJournal |
| 26 | MenuCloseJournal |

Examples:
```json
"events": [5,6]
"events": "MyMod_CustomOpen"
```

# 7. Animation Chains

Example:
```json
"animations": ["MyIdleStart","MyModAnimSwing","MyIdleLoop"],
"durations":  [0,             1000,              2500]
```

Rules:
- durations line up with animations by index.
- Leave durations out entirely if you don’t care about timing.
- Each animation entry:
  - If it resolves to an Idle (by ID rules) → that idle plays.
  - Otherwise treated as an animation event name.

Simple:
```json
"animations": ["MyPickupIdle"]
```

Mixed:
```json
"animations": ["000F2CA3","MyPlugin.esp~0x01234567","MyRawEventName"]
```

---

# 8. Filters (Optional)

If you skip filters, the definition applies broadly (just the event is checked).

| Filter | Purpose |
|--------|---------|
| forms | Restrict to specific item IDs or groups |
| form_types | Restrict to certain form types |
| keywords | Item must have these keywords |
| actors | Only these actors |
| actor_keywords | Actor must have these keywords |
| locations | Only in these locations |

Group files live in:  
Data/SKSE/Plugins/DAF/formGroups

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
    "MyPlugin.esp~0x01ABCDEF"
  ],
  "forms": [
    "IronSword",
    "00012EB7",
    "MyPlugin.esp~0x01ABCDEF"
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
| File ignored | Wrong folder level | Place in animData/YourFolder/ |
| Not listed in log | Wrong extension | Must be .json |
| Animation not playing | Filters too strict / wrong event | Temporarily remove filters & test |
| ID not found | Typo or format issue | Re-check IDs (plugin~0x..., 8-hex FormID, EditorID) |
| Wrong definition chosen | Priority misunderstanding | Lower number wins |
| delay true returns 0 | All durations are 0 | Use a number or add durations |
| Custom event unused | Not triggered | Other mod must send it (future doc) |

---

# 13. Pre-Test Checklist

- [ ] File is in animData/MyMod/ (one folder deep)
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
  "animations": ["YourIdleOrAnimName"],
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