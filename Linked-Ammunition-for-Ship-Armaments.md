# Overview
Ship armaments (subtype: armament) can fire using a linked ammo item stored on the same actor (in the ship’s cargo). When an armament has a valid ammo link, damage rolls use the linked ammo’s stats instead of the armament’s own damage information. This supports ammo types (missiles, torpedoes, specialized rounds) that change damage per shot.

# Setup
1. Create or import an Ammo item suitable for ships (e.g., Missile, Torpedo, Nuclear Missile).
1. Open the Armament item on the ship (e.g., Turret/Weapon; subtype armament).
1. Set Ammo Link to the ammo item you want this armament to use.
1. Ensure the linked ammo has a quantity value (on displacement tab) and corresponding damage formulas and any special flags (e.g., weapon type)

# How It Works
On a successful hit or rolling damage directly, if there is a valid ammo link, the system swaps to the linked ammo item for damage resolution. If no valid ammo link is present, the armament’s own damage is used.

## Depletion and Reloading
If you track ammo on the ship sheet, you need to decrease the loaded quantity (that ammo already in the weapon) manually using the +/- buttons.  These quantities are also shown on the armament's sheet under the attack tab (Ammunitions fields). The armament can be reloaded from the cargo ammo by clicking on the circular arrow.

# Best Practices
- Keep ammo items scoped to the same ship actor to avoid broken links. Don't link from compendiums.
- Use distinct ammo items for different payloads (HE, Nuclear, etc.) to make swaps explicit.
- Name ammo items clearly so GMs can see which payload is active in logs.

# FAQ
- Can multiple armaments share the same ammo? Yes, but each armament tracks its own link.
- Can I hot-swap ammo mid-combat? Yes; change the Ammo Link or adjust quantities, then roll again.
- Does linked ammo change to-hit? No; it only replaces the damage/effects item for damage resolution.