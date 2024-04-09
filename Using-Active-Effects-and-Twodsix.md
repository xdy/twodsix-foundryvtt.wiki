# Overview
Twodsix now includes the ability to add active effects either directly to Travellers or attached to items/traits (that transfer to an actor when the item is attached).  Such active effect convey bonuses and penalties to an actors attributes.  Most of the attributes can be changed with an active effect - including skills.  For more on how active effects work in Foundry, see this page https://foundryvtt.com/article/active-effects/.  

There is a new tab on the actor's sheet that shows which effects (both active and inactive) are attached to an actor.  Also, at the bottom of most items there are buttons to create, edit and/or delete active effects on items. Note that if you edit an active effect on an item already attached to an actor, it will also modify the effect on the actor, too. Note that for items that can be equipped/carried/stored, the effect is _only_ active when the item is equipped.

All editing of effects uses the standard FVTT dialog for Active Effects.

Effects apply to EVERY roll that actor makes. So don't use active effects where the bonus is situational.  For example, if a melee weapon confers a +1 attack bonus, put that bonus in the weapon's skill modifier field and not as an effect.

Attributes changed by an active effect will show the revised value in orange font. Hovering on the changed attribute shows a tooltip for the changes applied.  Note that base value (the attribute value before the AE's change) aren't known for token/unlinked actors.

Here is an example.

<img width="934" alt="Screenshot 2023-01-24 at 9 14 14 AM" src="https://user-images.githubusercontent.com/72580196/214332486-1ef8e00e-ef0f-43ce-89af-715de7185454.png">

A helpful option is to display condition icons on the actor image.  This setting is under display settings and will show icons for all effects active on the actor.

<img width="645" alt="Screenshot 2023-01-24 at 9 21 59 AM" src="https://user-images.githubusercontent.com/72580196/214334707-7bba728a-0659-4734-a7b8-089d02685e65.png">

# Using Item active effects
You have to enable in debug settings.  

<img width="646" alt="Screenshot 2023-01-24 at 9 05 47 AM" src="https://user-images.githubusercontent.com/72580196/214330304-8447d099-4f29-4d65-b55a-e7adfb6f35b3.png">

**_Note that if you turn off this setting, any effects on actors due to items will be deleted.  This deletion cannot be reversed by re-enabling the option._**

# Data Paths
Most data (the "Attribute Key") that you will want to change begin with "system." The Foundry link above has good instruction on how to find data paths - so start there.  Here is a recent capture of the Traveller data object.  It does not include the "system." prefix, which is required.

<img width="773" alt="Screenshot 2023-01-24 at 12 18 18 PM" src="https://user-images.githubusercontent.com/72580196/214375524-f888ba67-2d04-4b23-9e40-cb908cb8d7bd.png">

Another quick way to find attribute keys is to look at the Token Resources Tab, and then open the attribute list (again you'll need to prefix with "system." for the AE change).  To change the strength value for an actor, the attribute key would be "system.characteristics.strength.value".  To change a skill, use the "Simplified Skill Name" that appears on the skill sheet.  For example, "Gun Combat" would have a key of "system.skills.GunCombat".  Note that ".value" is not needed in this case as you are modifying a proxy for the skill, not the skill directly. Below is an image of some possible effect changes.

<img width="614" alt="Screenshot 2023-01-24 at 8 59 32 AM" src="https://user-images.githubusercontent.com/72580196/214328854-105febe6-b722-46e1-93e6-0991db63b118.png">

Note that you can stack multiple effects on an actor and attribute.  However as the order of calculation is set by FVTT, you may get unexpected results if you mix override and add effects.

# CUSTOM Change Mode
The CUSTOM mode for active effects is now supported.  By default, the CUSTOM mode _adds_ a value based on a valid, deterministic (no dice terms) roll formula.  For example, `(@system.characteristics.strength.value - 8)/2` as an effect value will subtract 8 from the actor's base strength value then divide by two.  _The result of this math is subsequently added to the specified key for the ActiveEffect.  Note that it may be possible to create circular references.  Please be cautious when using this mode._

As of version 4.24 of Twodsix, the way CUSTOM mode modifies the key value can be specified (similar to a regular active effect).  A '+' prefix to the formula (or no operator) adds the roll formula.  An '=' prefix OVERRIDES the key value with the formula.  A '*' or '/' prefix multiplies or divides respectively.

As an example of how this might be useful -
Supposed you have powered armor that adds +4 to strength and dexterity values but only for the purposes of rolls and encumbrance (not hit points).  You can modify the effects for the powered armor by changing the mod values for strength and dexterity and adding to the max encumbrance.  For the example, encumbrance formula is `3 * (7 + @characteristics.strength.mod)` It will look like:
 
<img width="699" alt="Screenshot 2023-12-26 at 11 11 49 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/b081d6fe-363c-4ccb-9ca0-39e5a23d8db0">

The formulas are:

* `system.characteristics.strength.mod` : `=floor((@system.characteristics.strength.value + 4 - 6)/3)`
* `system.characteristics.dexterity.mod` : `=floor((@system.characteristics.dexterity.value + 4 - 6)/3)`
* `system.encumbrance.max`: `=(floor((@system.characteristics.strength.value + 4 - 6)/3) + 7)*3`

Active on an actor:

<img width="824" alt="Screenshot 2023-12-26 at 11 27 30 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/84c6b295-25c8-4e9a-8fc9-06222967a513">

