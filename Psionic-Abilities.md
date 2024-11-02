# Introduction
With version 5.11, basic support for psionic abilities has been added to Twodsix.  Abilities (or talents) are specific actions that a psionic actor can take - similar to spells.  Not that only basic support is provided at this time.  

# Additional Rules Setting
Some rulesets require a skill roll to successfully use the psionic ability.  Cepheus Engine is an example of a system where a skill roll is required to use Psionic Abilities.  Other rules sets, such as Cepheus Deluxe Enhanced Edition, only require the expenditure of psionic points - there is no skill roll.  To accommodate this difference, there is a new advanced rule setting (under rolls tab) to define whether or not a skill roll is needed to use a psionic ability.

<img width="664" alt="Screenshot 2024-11-01 at 10 25 33 AM" src="https://github.com/user-attachments/assets/b7eb2675-942f-4912-9034-6ada758e8d39">


# Ability Sheet
The psionic ability sheet looks very similar to a spell or trait sheet, but depends on the [Psionics Require Roll](test) With the 

<img width="549" alt="Screenshot 2024-11-01 at 10 14 37 AM" src="https://github.com/user-attachments/assets/e6d601a2-7445-4c7d-8d9e-23ecb79fcab1">

All these fields are used with other sheet, such as damage (specified as a roll formula) or range (a value or band depending on the rules setting). Not all abilities cause damage - thus the damage field may be left as zero or blank so that no roll is made. Unique is the Psionic Points Cost (described below).


# Psionic Points Cost
Many abilities can be scaled to affect things such as range, damage, or the power of the ability.  Twodsix does not automatically calculate the number of psionic points used.  Rather, each ability has a default value (Psionic Points Cost).  The player is prompted to enter the number of points used, with the default value being preset.  So any adjustment for range or strength must be made manually.  Points are automatically deducted from the Psionic Strength characteristic.  If there are remaining points, these are added as damage.  If no points are selected, the action is stopped (i.e. no potential damage roll).

<img width="217" alt="Screenshot 2024-11-01 at 10 11 29 AM" src="https://github.com/user-attachments/assets/1e4cecad-f335-4d57-857f-12776f34ed59">

# Traveller Sheet
A new section for Psionic Abilities appears on the info tab for the Traveller sheet - just below traits.

<img width="517" alt="Screenshot 2024-11-01 at 10 18 01 AM" src="https://github.com/user-attachments/assets/d14e5456-2b8b-4149-b9b3-ca647e2072e9">

Clicking the name of the ability sends a description of it to chat.  Clicking on the PP (Psionic Points) activates the ability and prompts the user to roll a skill and/or specify the number of points to use. Note that the actor must have at least one psionic point in order to make a roll.  Otherwise the system stops the action and shows a warning.

