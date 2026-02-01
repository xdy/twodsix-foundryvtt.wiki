# Overview
Twodsix includes the ability to add active effects either directly to Travellers or attached to items/traits (that transfer to an actor when the item is attached).  Such active effect convey bonuses and penalties to an actors attributes.  Most of the attributes can be changed with an active effect - including skills.  For more on how active effects work in Foundry, see this page https://foundryvtt.com/article/active-effects/.  

There is a new tab on the actor's sheet that shows which effects (both active and inactive) are attached to an actor.  Also, at the bottom of most items there are buttons to create, edit and/or delete active effects on items. Note that if you edit an active effect on an item already attached to an actor, it will also modify the effect on the actor, too. Note that for items that can be equipped/carried/stored, the effect is _only_ active when the item is equipped.

All editing of effects uses the standard FVTT dialog for Active Effects.

Effects apply to EVERY roll that actor makes. So don't use active effects where the bonus is situational.  For example, if a melee weapon confers a +1 attack bonus, put that bonus in the weapon's skill modifier field and not as an effect.

Attributes changed by an active effect will show the revised value in orange font. Hovering on the changed attribute shows a tooltip for the changes applied.  Note that base value (the attribute value before the AE's change) aren't known for token/unlinked actors.

Here is an example.

<img width="934" alt="Screenshot 2023-01-24 at 9 14 14 AM" src="https://user-images.githubusercontent.com/72580196/214332486-1ef8e00e-ef0f-43ce-89af-715de7185454.png">

A helpful option is to display condition icons on the actor image.  This setting is under display settings and will show icons for all effects active on the actor.

<img width="645" alt="Screenshot 2023-01-24 at 9 21 59 AM" src="https://user-images.githubusercontent.com/72580196/214334707-7bba728a-0659-4734-a7b8-089d02685e65.png">

_NOTE: As of Foundry v14, Active effects have changed significantly.  Core active effect change values now natively support roll formula values, i.e. values that depend on actor data - such as_ '@characteristics.strength.value'. _So CUSTOM type Active Effects are no longer needed.  The first compatible v14 release of Twodsix will include a one-time migration to core Foundry AE types. Custom will still be supported for a while, but note that the formulas are no longer prefixed with_ `@system.`.  _The migration should correct these formulas too._

# Using Item active effects
You have to enable the feature to use item effects (that are transferred to an actor) in debug settings.  

<img width="646" alt="Screenshot 2023-01-24 at 9 05 47 AM" src="https://user-images.githubusercontent.com/72580196/214330304-8447d099-4f29-4d65-b55a-e7adfb6f35b3.png">

**_Note that if you turn off this setting, any effects on actors due to items will be deleted.  This deletion cannot be reversed by re-enabling the option._**

# Data Paths
Most data keys you will change no longer require a leading system. prefix. Use the attribute path starting at the root of the actor data model (for example `characteristics.strength.value` instead of `system.characteristics.strength.value`). Similarly, skill keys use the simplified skill name under skills (for example `skills.GunCombat` rather than `system.skills.GunCombat`). If you find older examples in this page that include system. you can drop that prefix.

<img width="773" alt="Screenshot 2023-01-24 at 12 18 18 PM" src="https://user-images.githubusercontent.com/72580196/214375524-f888ba67-2d04-4b23-9e40-cb908cb8d7bd.png">

Another quick way to find attribute keys is to look at the Token Resources Tab, and then open the attribute list (again you'll need to prefix with "system." for the AE change).  To change the strength value for an actor, the attribute key would be "system.characteristics.strength.value".  To change a skill, use the "Simplified Skill Name" that appears on the skill sheet.  For example, "Gun Combat" would have a key of "system.skills.GunCombat".  Note that ".value" is not needed in this case as you are modifying a proxy for the skill, not the skill directly. Below is an image of some possible effect changes.

<img width="614" alt="Screenshot 2023-01-24 at 8 59 32 AM" src="https://user-images.githubusercontent.com/72580196/214328854-105febe6-b722-46e1-93e6-0991db63b118.png">

Note that you can stack multiple effects on an actor and attribute.  However as the order of calculation is set by FVTT, you may get unexpected results if you mix override and add effects.

# CUSTOM Change Mode
You do not need to select a special "CUSTOM" active-effect change mode just to use formulas. Foundry now accepts deterministic roll/formula expressions directly in AE value fields without an extra custom-mode step. Also, formulas no longer need the system. prefix — reference attributes by their data-path without system. (for example `characteristics.strength.value`).

Derived data may still be used in formulas, but be mindful of calculation order and possible circular references. When using derived values, test effect ordering and priorities: mixing override/add/multiply modes across multiple AEs can produce unexpected results if priority matters, so keep related calculations consistent.

As an example of how this might be useful -
Supposed you have powered armor that adds +4 to strength and dexterity values but only for the purposes of rolls and encumbrance (not hit points).  You can modify the effects for the powered armor by changing the mod values for strength and dexterity and adding to the max encumbrance.  For the example, encumbrance formula is `3 * (7 + @characteristics.strength.mod)` It will look like:
 
<img width="698" alt="Screenshot 2024-04-09 at 2 36 14 PM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/a28ec854-4c4e-4039-9254-4e9e155793c7">


The formulas are:

* `system.characteristics.strength.mod` : `=floor((@characteristics.strength.value + 4 - 6)/3)`
* `system.characteristics.dexterity.mod` : `=floor((@characteristics.dexterity.value + 4 - 6)/3)`
* `system.encumbrance.max`: `=(floor((@characteristics.strength.value + 4 - 6)/3) + 7)*3`

Active on an actor:

<img width="824" alt="Screenshot 2023-12-26 at 11 27 30 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/84c6b295-25c8-4e9a-8fc9-06222967a513">

# Active Effects on Skills
Skills are embedded items on the actor in Twodsix.  Thus, there isn't a direct way to change them.  However, actors have a 'getter' object for skill level under the data path `system.skills` where the keys of the object are the Simplified Skill Name for the skill and the value is the level.  To find the simplified skill name, open the skill sheet from the actor and note the simplified skill name.

<img width="548" alt="Screenshot 2024-11-22 at 8 19 56 AM" src="https://github.com/user-attachments/assets/b3f0f14e-5dc0-4498-83a2-ffb035ff048a">

Then, create the effect using this simplified name as follows (be certain to include the system prefix):

<img width="581" alt="Screenshot 2024-11-22 at 8 21 51 AM" src="https://github.com/user-attachments/assets/93d503a7-0f28-488b-a65b-6befd93d9c12">

On the skill list, you should now see an "adjusted" value for the skill level based on the active effect.  This is the new value for the skill using the AE.

<img width="534" alt="Screenshot 2024-11-22 at 8 23 18 AM" src="https://github.com/user-attachments/assets/92895779-923d-452f-86d7-6312c7fed779">

# Active Effects and Initiative Rolls
There is no init value on the actor as it is a combatant attribute.  You can cheat by making a up a variable like "system.initiativeBonus" for the effect and add "+@initiativeBonus" to the end of the initiative formula in rules settings.

![image](https://github.com/user-attachments/assets/a61fc466-2633-4e9f-9f5b-3dbc2c7c7198)

![image](https://github.com/user-attachments/assets/442ae8e3-1bbc-4c55-a137-9453baf151cc)

# Multiple Active Effects with Maximum Encumbrance
Because the maximum encumbrance calculation is based on a formula in settings, calculations of the value for `system.encumbrance.max` can be complex as it is both a derived attribute and it can depend on a derived attribute.  This can lead to some odd results in calculating the final value if multiple AE's affect `system.encumbrance.max`.  To avoid such issues, version 6.9+ now includes and `system.encumbrance.offset` value which is directly added to the `system.encumbrance.max` calculation.  This attribute is only accessible through active effects or macros.  For example, an AE may be affecting maximum encumbrance through an item (e.g. power armor) and also there is an actor effect that changes STR.mod (due to gravity). In such a situation, the offset value is helpful.