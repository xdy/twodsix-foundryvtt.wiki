# Introduction
Release 4.11 adds the feature to include a target modifier list with the roll dialog.  This feature is fully custom and allow one to specify common roll modifiers that are typically encountered during combat (but are difficult for the system to detect).  An example is the target being in cover.
# Roll Setting
There is a new string setting under Advanced Ruleset Settings -> Rolls -> List of target modifiers.  It is a _comma separated_ list of the various modifiers that will appear in the select list. An image of the setting appears below,

<img width="661" alt="Screenshot 2023-12-13 at 11 59 57 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/d31ecd21-cce9-4d99-85e7-0e18b7501488">

The string format has the form 'label1 +/-value2, label2 +/-value2'.  For example, the common Cepheus Deluxe modifiers would appear like: 
`Obscured -1, Cover (hard) -2, Cover (heavy) -3, Cover (total) -4, Running -1, Prone (ranged) -2, Darkness -2, Dim Light -1, Shield -1, Overwatch w/Shield -2`
A 'None 0' modifier is automatically added to the list and is the default. The use of a plus sign in front of positive modifier is optional.  If the field is blank (i.e. an empty string), Target Modifiers are not shown in the roll dialog.

Default, common settings have been added to rules sets that are allowed to have customization.

# Usage
Target modifiers can be applied to any _item_ roll. A new select field will appear on the roll dialog (listed as Target DM): 

<img width="399" alt="Screenshot 2023-12-13 at 12 07 45 PM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/131393cb-48d3-4e82-a8eb-98b7348e3312">

The user may then select the appropriate Target Modifier before the roll.

<img width="407" alt="Screenshot 2023-12-13 at 12 08 52 PM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/499e2916-0d95-4758-b2a2-69571809b25f">

The roll modifier will appear in the roll chat message.

<img width="289" alt="Screenshot 2023-12-13 at 12 10 08 PM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/82d924ca-4dc2-4ab8-9bc1-447ceaf3ddfe">

Note that only one modifier may be selected. So if you have combined modifiers (e.g. prone and in cover) for your rules, you'll need to create those as separate options.

# Option Linking to Statuses
With Twodsix v5.3.0, users can now link token/actor status conditions to target DM automatically.  This is done by expanding description string to the format `label1 +/-value2 | status tooltip`. For example (in English), the format for an automatic cover modifier could be `Cover (hard) -2 | In Cover,`. The status tooltip string must be an exact match to the status tooltip.  

<img width="507" alt="Screenshot 2024-07-06 at 8 01 45 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/d50b2507-85c9-40e0-b841-fa78e7a47f32">

As of version 5.4.0, it is now possible to link actor traits to a target DM.  Instead of a status name, use the trait name after the vertical bar. Note that the name must be an exact match (capitalization counts).

For single targets, the Target DM modifiers will auto populate in the roll popup form.  They can be amended as desired.  For multiple targets, the target DM will be automatically selected for each target _unless_ a target DM is selected in the popup form.  If any target DM is selected in the popup form with multiple targets, this acts as an _override_ and any status conditions or traits are ignored.