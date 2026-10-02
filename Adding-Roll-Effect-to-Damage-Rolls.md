# Basics
Prior to v7.6.4, the roll effect could only be added to a damage roll after the damage roll formula was calculated.  And that would only happen when the settings to add effect to damage were enabled. With v7.6.4 and later, you can add an attack's effect to damage automatically, or you can place the effect exactly where you want it _in an item's damage formula_.

# Choose Automatic Effect

Open **Configure Settings** and find the Twodsix system settings:

- Turn on **Add effect when rolling damage** to add the effect automatically to personal and other non-ship item damage.
- Turn on **Add effect to ship damage** to add the effect automatically to ship weapon damage.

Only the setting for the item being used applies. With the setting on, a nonzero effect is added to the main damage roll. Turn it off if you do not want an automatic effect bonus.

# Put Effect in a Damage Formula

To control where the effect is applied, include `@effect` in the item's damage formula. For example:

```text
2d6 + @effect
```

If the formula includes `@effect`, Twodsix uses that formula expression instead of adding the effect automatically. For example, with an effect of 3, `2d6 + @effect` adds 3 once, even when automatic effect is enabled. The same rule applies if you edit the damage formula in the roll dialog.

Component radiation-damage formulas can also use `@effect`, but radiation damage does not receive an automatic effect bonus. The formula must include `@effect` to use it.

# Manual Damage

**Add effect when rolling manual damage** is a separate setting. It controls applying the effect from a recent chat roll when damage is applied manually; it does not control the automatic bonus on an item damage roll described above.