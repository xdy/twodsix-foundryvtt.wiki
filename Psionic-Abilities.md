# Introduction
With version 5.11, basic support for psionic abilities has been added to Twodsix.  Abilities (or talents) are specific actions that a psionic actor can take - similar to spells.  Note that only basic support is provided at this time.  For example, abilities that scale with use are not supported.

# Additional Rules Setting
Some rulesets require a skill roll to successfully use the psionic ability.  _Cepheus Engine_ is an example of a system where a skill roll is required to use psionic abilities.  Other rulesets, such as _Cepheus Deluxe Enhanced Edition_, only require the expenditure of psionic points - there is no skill roll.  To accommodate this difference, there is a new advanced rule setting (under rolls tab) to define whether or not a skill roll is needed to use a psionic ability.

<img width="664" alt="Screenshot 2024-11-01 at 10 25 33 AM" src="https://github.com/user-attachments/assets/b7eb2675-942f-4912-9034-6ada758e8d39">


# Ability Sheet
The psionic ability sheet looks very similar to a spell or trait sheet, but depends on the [Psionics Require Roll](https://github.com/xdy/twodsix-foundryvtt/wiki/Psionic-Abilities#additional-rules-setting) setting. With this setting true, the item sheet looks like, 

<img width="548" alt="Screenshot 2024-11-07 at 3 39 20 PM" src="https://github.com/user-attachments/assets/42076065-622e-4f33-a2e1-85e52251ec0c">

When the setting is false, the 'Assign Skill', 'Difficulty Modifier', and 'Roll/Dice Modifier' fields are hidden.  _Also, it is important to note that the Roll/Dice modifier acts as a "level" for those rules that require individual levels for abilities / talents. This Roll/Dice Modifier Value is listed as 'Level' on the Traveller info and Psionic Ability sheet._

Most all the fields that appear on the Psionic Ability Sheet are used on other sheets, such as damage (specified as a roll formula) or range (a value or band depending on the rules setting). Not all abilities cause damage, however - thus the damage field may be left as zero or blank so that no damage roll is made. Unique to the Psionic Ability item sheet is the Psionic Points Cost (described below).

# Psionic Points Cost
Many abilities can be scaled to affect things such as range, damage, or the power of the ability.  Twodsix does not automatically calculate the number of psionic points used.  Rather, each ability has a default value (Psionic Points Cost).  The player is prompted to enter the number of points used, with the default value being preset in the popup window.  Thus, any adjustment for range or strength must be made manually by the person rolling.  Points are automatically deducted from the Psionic Strength characteristic.  If there are remaining points after all psionic strength is used, these additional points are added as damage.  If no points are selected, the action is stopped (i.e. no potential damage roll).

<img width="217" alt="Screenshot 2024-11-01 at 10 11 29 AM" src="https://github.com/user-attachments/assets/1e4cecad-f335-4d57-857f-12776f34ed59">

# Traveller Sheet
A new section for Psionic Abilities appears on the info tab for the Traveller sheet - just below traits.  This section is only shown if the PSI attribute is displayed.

<img width="497" alt="Screenshot 2024-11-07 at 3 41 46 PM" src="https://github.com/user-attachments/assets/ec150100-5e06-49b5-bc1a-f07f0876b528">

Clicking the name of the ability sends its description to the chat.  Clicking on the 'Pts.' (Psionic Points) activates the ability and prompts the user to roll a skill and/or specify the number of points to use. _Note that the actor must have at least one psionic strength point in order to make a roll._  Otherwise, the system stops the action and shows a warning.

# Psionic Damage
Using a psionic ability defaults to the psionic damage type (as opposed to ballistic, for example).  Note that the psionic damage type _ignores_ primary armor (but not secondary) when calculating damage. If you change the damage type on the Psionic Ability sheet from Psionic to something else, primary armor protection is applied normally. 