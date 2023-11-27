# Basics
With release v4.7.0, Twodsix now includes a basic ability to include range modifiers for attack rolls. This feature only works for an active combat scene where there are tokens on a map.  To use, at least one token must be targeted before rolling the attack.  If no token is selected, no range modifiers are calculated.  The modifier is calculated based on the grid distance (e.g. number of squares times the square size) and not the Euclidean distance.  This measurement matches how the ruler works.  Also, there is a new rules setting (under Advanced Rules Settings -> General) that sets the calculation method for the modifier.
# Calculation Methods
There are four different calculation methods include in Twodsix to determine the range modifier.  This covers the various rulesets included and is automatically set when a ruleset is chosen (although it can be overridden).
1. None - This sets the calculation so that no modifier is applied.
2. Range Bands By Weapon Type - This is the Cepheus Engine method for calculating range modifiers (https://www.orffenspace.com/cepheus-srd/personal-combat.html#range). Briefly, each weapon is classified with a range type under the "Range Band" field.

  <img width="439" alt="Screenshot 2023-11-27 at 11 45 45 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/d96e7d57-9bbe-4923-a370-8411ca549bb4">

  This field is now a select option rather than a freeform text field (_note any existing weapons will need to have this field updated to work_).  The options are (per the CE SRD rules): Close Quarters, Extended Reach, Thrown, Pistol, Rifle, Shotgun, Assault Weapon, and Rocket.

3. Single Range Value - This method uses a single numeric input from the _Range_ field on the weapon, e.g. 200. The MgT2 rules follow this calculation method.  If the target range is less than or equal to one quarter of the weapon range, a +1 modifier is added; less than or equal to the range results in zero modifier, less than or equal to twice the range: -2 modifier,
4. Double Range Value