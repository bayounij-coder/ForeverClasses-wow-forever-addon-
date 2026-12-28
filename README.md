# ForeverClasses

A lightweight, high-performance personal resource and ability tracking HUD built for **World of Warcraft: Forever** and modern WoW engine builds (10.0+ / 11.0 / 12.0 / Midnight / 1.60.1).

> [!IMPORTANT]
> **Community Feedback Wanted:**
> While core mechanics and classes such as **Rogue**, **Paladin**, and **Shaman** have been thoroughly refined, classes like **Warrior**, **Mage**, **Hunter**, **Druid**, **Priest**, and **Warlock** are still in active testing and have not yet been comprehensively field-tested.
> 
> We are actively looking for player feedback! If you play any of these classes, please report any bugs or suggestions regarding ability tracking, buff durations, or resource display to help us polish every class.

---

## Features

### 1. Dynamic Resource HUD
- **Health Bar:** Live health status with configurable numeric and percentage text overlays.
- **Class-Colored Health Bar:** Optional setting to tint the health bar by your character's class color.
- **Upcoming Heals (Heal Prediction):** Renders incoming direct and over-time heals seamlessly on the health bar.
- **Absorb Shields:** Shows your shield on the health bar. An incoming heal moves it to the right: health, then heal, then shield. The edge of the bar glows when you have a shield at full health.
- **Dynamic Power Bar:** Automatically detects your active power type with zero combat taint:
  - **Mana (Blue)** for Priests, Mages, Warlocks, Druid casters, Paladins, Shamans, and Hunters.
  - **Rage (Red)** for Warriors and Druid Bear form.
  - **Energy (Yellow)** for Rogues and Druid Cat form.
- **Dynamic Class Crest Minimap Button:** Shows your animated high-resolution class crest orbiting the minimap rim.
- **HUD Size:** Make the whole HUD smaller or bigger, from 80% to 150%, in `/fc` → Position.

### 2. Combat Indicators & Debuffs
- **Rogue / Feral Combo Points:** Crisp circular combo point orbs rendered smoothly beneath the HUD in combat.
- **Harmful Debuffs Tray:** Docked to the right of the HUD, displaying up to 5 harmful combat debuffs with dispel-type colored borders and countdown timers.
- **Debuff Exclusion System:** Filter out non-combat exhaustion or buffs (such as Campfire XP exhaustion) with `/fc ignore <name>`.
- **Low Health Danger Warning:** Full-perimeter crimson border pulse and flashing red alert bar when player health drops to $\le 33\%$ HP (customizable threshold).
- **Interrupt Alert:** Your interrupt lights up when your target casts something you can stop and the ability is ready. A grey X shows on casts that can't be interrupted. The ability has to be on your ForeverClasses bar.

### 3. Ability & Cooldown Management Bar
- **Docked Directly Above Health Bar:** 7-slot customizable tray cleanly centered over your health bar (30×30px icons, 4px gaps, 234px width perfectly framing the 240px health bar).
- **Drag & Drop Customization:** Open your Spellbook (`P`) or bag and drag any spell or item directly onto slots 1–7.
- **Dual Spec Bars:** Each talent spec keeps its own abilities (and quick swap pools). Switching spec loads that spec's bar automatically; a new spec starts with an empty bar.
- **Rich Visual States:**
  - **Ready:** Crisp full-color icon.
  - **On Cooldown:** Darkened icon + cooldown spiral sweep + numeric countdown (`24s`, `1.5m`).
  - **Active Buff:** Radiant golden border glow and gold duration countdown while the buff is active on you (*Sprint*, *Evasion*, *Blade Flurry*, etc.). It follows the real buff, so it stops when the buff is used up or removed.
  - **Out of Mana / Energy:** Subtle blue tint indicator.
  - **GCD:** Smooth spiral sweep without numeric countdown clutter.
  - **Charges / Stacks:** Counter displayed in the bottom-right corner.
  - **Your Debuff on the Target:** The icon counts down the time left on your target, with stacks. If the debuff lasts longer than a short cooldown, it shows as a small strip at the top of the icon.
  - **Empty / Unassigned:** Displays slot number out of combat; automatically hidden during combat.
- **Modern Engine First:** Fully compatible with modern `C_Spell`, `C_Item`, and `C_UnitAuras` APIs without taint.

### 4. Rogue Tools
- **Both Weapons at a Glance:** Two small slots under the bars show the poison on each weapon, the charges left, and a line that shrinks as time runs out.
- **Low Poison Warning:** The slot turns gold when charges run low (you choose the limit, from 5 to 50) or when 2 minutes or less are left. An optional sound plays once when a poison gets low or runs out.
- **Quick Apply:** Right-click a slot out of combat to pick a poison from your bags.
- **Missing Poison Reminder:** A chat message at login, after combat and on ready check if a weapon has no poison.
- **Icons on the Left:** Deadly Poison with its stacks on the target, plus *Sprint* and *Evasion* while they are active.
- **Boot Knife:** With this talent, the *Shank* icon shows how long your next finisher costs less Energy.

### 5. Shaman Tools
- **Totem Bar:** Your active totems and their time left, under the bars.
- **Weapon Enchant:** One icon shows the enchant on your weapon and its time left. It turns gold in the last 5 minutes and red when the enchant is missing.
- **Quick Change:** Right-click the icon out of combat to cast *Windfury*, *Rockbiter*, *Flametongue* or *Frostbrand*. Only the ones you have learned are listed.
- **Missing Enchant Reminder:** A chat message when your weapon has no enchant.

---

## Installation

1. Copy the `ForeverClasses` folder into your WoW AddOns directory:
   ```text
   World of Warcraft/_forever_/Interface/AddOns/ForeverClasses
   ```
2. Start the game or type `/reload` if already logged in.
3. Ensure **ForeverClasses** is enabled in your AddOn list.

---

## Slash Commands

You can use standard space-separated commands or instant hyphenated commands:

| Command | Hyphenated Shortcut | Description |
| :--- | :--- | :--- |
| `/fc` | `/fc` | Opens the graphical settings panel. |
| `/fc cd` | `/fc-cds` | Toggles the Ability & Cooldown Bar on/off. |
| `/fc testcd` | `/fc-testcd` | Simulates 7 signature cooldown states for 8 seconds. |
| `/fc listcds` | `/fc-listcds` | Lists abilities and items assigned to slots 1–7. |
| `/fc cd <slot> <spell>` | — | Assigns an ability to a slot (e.g. `/fc cd 1 Kick`). |
| `/fc clearcd <slot>` | — | Clears a slot 1–7 (or Shift-Right-Click the slot icon). |
| `/fc cddebug` | `/fc-cddebug` | Diagnoses live cooldown detection APIs and slot values in chat. |
| `/fc debuffs` | `/fc-debuffs` | Toggles harmful debuff icons display. |
| `/fc testdebuff` | `/fc-testdebuff` | Simulates 3 harmful debuffs for 8 seconds. |
| `/fc ignore <name>` | — | Adds a debuff to the exclusion list (e.g. Campfire exhaustion). |
| `/fc unignore <name>`| — | Removes a debuff from the exclusion list. |
| `/fc lowhealth` | `/fc-low` | Toggles low health danger warning. |
| `/fc threshold <%>` | — | Sets trigger percentage for low health alert (default 33%). |
| `/fc testlow` | `/fc-testlow` | Simulates low health warning pulse for 6 seconds. |
| `/fc testinterrupt` | — | Previews the interrupt alert for 8 seconds. |
| `/fc interruptdebug` | — | Prints what the game says about each cast of your target (useful for bug reports). |
| `/fc cp` | `/fc-cp` | Toggles Rogue circular combo points. |
| `/fc testcp` | `/fc-testcp` | Simulates combo points 1 to 5 CP build up. |
| `/fc totems` | `/fc-totems` | Toggles the Shaman totem bar. |
| `/fc testtotem` | `/fc-testtotem` | Simulates 4 active totems for 10 seconds. |
| `/fc classcolor` | `/fc-classcolor` | Toggles class-colored health bar. |
| `/fc icon` | `/fc-icon` | Toggles the class crest minimap button. |
| `/fc heals` | `/fc-heals` | Toggles upcoming heal prediction. |
| `/fc testheal` | `/fc-testheal` | Simulates an incoming heal for 5 seconds. |
| `/fc testabsorb` | `/fc-testabsorb` | Simulates absorb shields on the health bar. |
| `/fc both` | `/fc-both` | Status text shows both numbers and percentage. |
| `/fc num` | `/fc-num` | Status text shows numeric only. |
| `/fc pct` | `/fc-pct` | Status text shows percentage only. |
| `/fc sync` | `/fc-sync` | Status text syncs with game settings. |
| `/fc none` | `/fc-none` | Hides status text. |
| `/fc lock` | `/fc-lock` | Locks HUD firmly in place. |
| `/fc unlock` | `/fc-unlock` | Unlocks HUD for free movement dragging. |
| `/fc reset` | `/fc-reset` | Resets HUD position to center of screen. |
| `/fc debug` | — | Prints diagnostic information to chat. |
