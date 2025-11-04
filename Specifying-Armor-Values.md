# Overview

The Twodsix system supports flexible armor mechanics that work with both traditional flat armor values and percentage-based damage reduction.

# How Armor Works
The armor values are either the `Armor` or the `SecondaryArmor` field on the armor sheet.

<img width="591" height="695" alt="Screenshot 2025-10-31 at 9 07 24 AM" src="https://github.com/user-attachments/assets/454f182c-1f85-4b05-a409-d20fb05ea87d" />

## Flat Armor (Standard)

When armor has a value of **1 or greater**, it represents traditional armor points that directly reduce incoming damage:

- **Armor Value 5** = reduces damage by 5 points
- Multiple armor pieces **stack additively** (Armor 3 + Armor 2 = Total Armor 5)
- Armor Piercing (AP) reduces the effective armor value before damage is applied

**Example:** You take 10 damage with 4 armor and 2 AP:
- Effective armor = 4 - 2 = 2
- Final damage = 10 - 2 = 8 points

## Percentage Armor (Fractional Values)

As of Twodsix version 6.9, you can now specify armor that blocks a percentage of the damage. When armor has a value **between 0 and 1**, it represents a percentage of damage blocked:

- **Armor 0.5** = blocks 50% of incoming damage
- **Armor 0.25** = blocks 25% of incoming damage
- Multiple percentage armors **multiply together** instead of stacking additively

**Example with single percentage armor:** You take 10 damage with 0.5 armor:
- Final damage = 10 × (1 - 0.5) = 10 × 0.5 = 5 points

**Example with multiple percentage armors:** You wear two items with 0.3 (30%) and 0.4 (40%) armor:
- Combined armor = 1 - ((1 - 0.3) × (1 - 0.4)) = 1 - (0.7 × 0.6) = 1 - 0.42 = **0.58** (58% blocked)
- Taking 10 damage results in: 10 × (1 - 0.58) = 4 points (rounded down)

_Please note that if you also want to use active effects that change fractional armor value, you **must** use the `CUSTOM` calculation mode._

## Mixed Armor Types

You **cannot mix** flat and percentage armor on the same character:
- If all equipped armor has a fractional value (0 < armor < 1), all armor is treated as percentage-based and the protection is compounded. If any equipped armor has a value >=1, then the calculation uses the flat approach.
- The system automatically handles this distinction based on the armor values equipped

# Secondary Armor

Secondary armor provides protection against **specific damage types only**:

- Listed with protection types (e.g., "vs Energy", "vs Fire")
- Only applies when the damage type matches
- Stacks with primary armor (or uses maximum value if that setting is enabled)
- Displayed separately from primary armor value

**Example:** Armor with Primary 5, Secondary 3 (vs Energy):
- Against kinetic damage: 5 armor only
- Against energy damage: 5 primary + 3 secondary = 8 total armor

See this page [Secondary Armor](https://github.com/xdy/twodsix-foundryvtt/wiki/Secondary-Armor-and-Damage-Types) for more information.

# Settings That Affect Armor

## Use Maximum Armor Value
When enabled, only the **highest** armor value from your equipped items applies instead of stacking.

## Show Total Armor
Displays combined armor value on character sheet (disabled automatically for percentage armor, as total doesn't make sense).

## Armor Damage Formula
Determines how armor reduces damage in Cepheus Engine/Classic Traveller (affects calculation order).

## Ruleset
Cepheus Universal and Classic Traveller use different armor mechanisms.  For example with CU, primary armor doesn't apply as all armor has specific protections.  For Classic Traveller, armor increases the difficulty of hitting a target and doesn't reduce damage.

## Damage Type
Any damage raged as psionic damage bypass armor.