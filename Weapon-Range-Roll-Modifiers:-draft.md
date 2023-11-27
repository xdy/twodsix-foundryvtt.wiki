# Basics
With release v4.7.0, Twodsix now includes a basic ability to include range modifiers for attack rolls. This feature only works for an active combat scene where there are tokens on a map.  If using theater of the mind, modifiers will need to be added manually.  To use this feature, at least one token must be targeted before rolling the attack.  If no token is selected, no range modifiers are calculated and the roll happens as it normally does. There is a new rules setting (under Advanced Rules Settings -> General) that configures the calculation method for the modifier (described later).

# Limitations
Twodsix makes a number of simplifications to make the calculations feasible across the various rulesets.  The most important to understand is that the calculations in Twodsix always apply a range modifier (e.g. -2) to the roll rather than changing the difficulty.  For example, Cepheus Deluxe rules changes the roll difficulty from average to difficult if the range is between optimal and maximum.  Twodsix would impose a -2 penalty to the roll, instead.  This approach is functionally equivalent to changing the difficulty and has the added advantage of making all the calculation across the rulesets similar.

Other limitations is that for the calculations to be applied, 
* A token must be targeted (to calculate the distance). If more than one token is targeted, the range modifier is calculated for each roll.  _However, the range modifier does not appear in the roll dialog (since it may be different for each target)_.
* a player can control only one token on the active scene - with multiple tokens, the system doesn't know which actor to use.
* A GM must select _one_ active token
* The range to the target is calculated based on the grid distance (e.g. number of squares times the square size) and not the Euclidean distance.  This measurement matches how the ruler works. 

# Calculation Methods
## Types
There are four different calculation methods include in Twodsix to determine the range modifier.  This covers the various rulesets included and is automatically set when a ruleset is chosen (although it can be overridden).
1. None - This sets the calculation so that no modifier is applied.
2. Range Bands By Weapon Type - This is the Cepheus Engine method for calculating range modifiers (https://www.orffenspace.com/cepheus-srd/personal-combat.html#range). Briefly, each weapon is classified with a range type under the "Range Band" field.

  <img width="439" alt="Screenshot 2023-11-27 at 11 45 45 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/d96e7d57-9bbe-4923-a370-8411ca549bb4">

  This field is now a select option rather than a freeform text field (_note any existing weapons will need to have this field updated to work_).  The options are (per the CE SRD rules): Close Quarters, Extended Reach, Thrown, Pistol, Rifle, Shotgun, Assault Weapon, and Rocket.

3. Single Range Value - This method uses a single numeric input from the _Range_ field on the weapon, e.g. 200. The MgT2 rules follow this calculation method.  If the target range is less than or equal to one quarter of the weapon range, a +1 modifier is added; less than or equal to the range results in zero modifier; less than or equal to twice the range uses -2 modifier, and less than or equal to four times the range results in a -4 roll modifier.
4. Double Range Value - This method is common across the Stellagamma Publishing rulesets (e.g. Cepheus Deluxe or Cepheus Faster than Light).  The weapon range setting has two values specified, e.g., 100/200.  The first is the optimal value, and a range less than or equal to it results in no roll modifier.  A range less than or equal to the maximum but more than the optimal value results in a -2 roll modifier (functionally equivalent to increasing the difficulty by one step).  To use this method, the weapons range setting (on the item) _must_ use the '/' character to separate the two ranges.

For all that above methods, if the attack is infeasible, e.g. beyond maximum range, a -99 roll modifier is added to make the roll always fail.  be advised that ammunition will still be reduced, if applicable.

## Melee Range

