My name is GitHub Copilot.

Here’s a concise wiki entry you can drop into your project.

Title: Ship Armaments: Linked Ammo

Overview
- Ship armaments (subtype: armament) can fire using a linked ammo item.
- When an armament has a valid ammo link, damage rolls use the linked ammo’s stats instead of the armament’s own.
- This supports ammo types (missiles, torpedoes, specialized rounds) that change damage, effects, and traits per shot.

Setup
1) Create or import an Ammo item suitable for ships (e.g., Missile, Torpedo, Nuclear Missile).
2) Open the Armament item on the ship (e.g., Turret/Weapon; subtype armament).
3) Set Ammo Link to the ammo item you want this armament to use.
4) Ensure the linked ammo has:
   - Quantity/charges (if used by your system)
   - Damage formula and any special flags (e.g., rad damage, weapon type)

How It Works
- On damage, if the armament has ammoLink != "none" and the target ammo exists:
  - The system swaps to the linked ammo item for damage resolution.
  - The linked ammo’s damage formula, traits, and special effects apply.
- If no valid ammo link is present, the armament’s own damage is used.

Damage and Effects
- Net damage is computed based on current armor rules (system setting: shipDamageType).
- Radiation damage (e.g., nuclear payloads) and special effects in the payload are applied to the report:
  - DamageResult table entries are generated per your selected ruleset (CE, CD, CT, AC, CU).
  - Radiation reports are added when radDamage > 0, varying by ruleset and weapon type.

Depletion and Reloading
- If you track ammo:
  - Decrement the linked ammo’s quantity per shot (config-dependent).
  - When quantity reaches 0, either prevent firing or warn (depends on house rules/settings).
  - Reload by increasing the ammo item’s quantity or linking a new ammo item.

UI Cues
- On the armament sheet, the Ammo Link field shows the current linked ammo item.
- Chat damage cards indicate damage results and any radiation exposure.
- System notifications appear for “No Damage,” “Not a Ship Weapon,” or missing payloads.

Edge Cases
- Broken link: If the linked ammo item is deleted/moved, the system falls back to the armament’s damage.
- Invalid link: Ammo Link set to "none" disables the swap.
- Armor gating (ruleset AC) vs. reduction (CE/CD): Behavior is governed by the shipDamageType setting.
- Meson weapons: Ignore or pierce armor per rules; radiation varies by ruleset.

Best Practices
- Keep ammo items scoped to the same ship actor to avoid broken links.
- Use distinct ammo items for different payloads (HE, Nuclear, etc.) to make swaps explicit.
- Name ammo items clearly so GMs can see which payload is active in logs.

Troubleshooting
- “No ship weapon” warning: Ensure isArmament is set and you’re rolling from a ship armament.
- “No damage” warning: Net damage ≤ 0 after armor; verify weapon type, ruleset, and armor values.
- Radiation not showing: Confirm radDamage on the ammo payload or weapon and that your ruleset supports radiation messages.
- Wrong file/module errors in browser: Ensure the system.json points to the emitted entry file and that compiled JS paths match your dynamic imports.

FAQ
- Can multiple armaments share the same ammo? Yes, but each armament tracks its own link; quantities are per ammo item.
- Can I hot-swap ammo mid-combat? Yes; change the Ammo Link or adjust quantities, then roll again.
- Does linked ammo change to-hit? No; it only replaces the damage/effects item for damage resolution (unless your rules extend it).

This reflects the current behavior: if an armament has a valid Ammo Link, the linked ammo item replaces the armament for damage rolls and effects.