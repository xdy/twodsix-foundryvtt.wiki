# Introduction
Release 4.11 adds the feature to include a target modifier list with the roll dialog.  This feature is fully custom and allow one to specify common roll modifiers that are typically encountered during combat (but are difficult for the system to detect).  An example is the target being in cover.
# Roll Setting
There is a new string setting under Advanced Ruleset Settings -> Rolls -> List of target modifiers.  It is a _comma separated_ list of the various modifiers that will appear in the select list. An image of the setting appears below,

<img width="661" alt="Screenshot 2023-12-13 at 11 59 57 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/d31ecd21-cce9-4d99-85e7-0e18b7501488">

The string format has the form 'label1 +/-value2, label2 +/-value2'.  For example, the common Cepheus Deluxe modifiers would appear like: 
`Obscured -1, Cover (hard) -2, Cover (heavy) -3, Cover (total) -4, Running -1, Prone (ranged) -2, Darkness -2, Dim Light -1, Shield -1, Overwatch w/Shield -2`
A 'None 0' modifier is automatically added to the list and is the default. The use of a plus sign in front of positive modifier is optional.

# Usage