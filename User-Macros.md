# User Macro Description and Discussion
The folder [user_macros](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros) contains a series of script macros that can be run inside of foundry.  These macros extend or add utilities to help the GM or player.  Each subfolder of the [user_macros](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros) directory holds associated macros and rollable tables associated with different functionality.  

## Organization of the Folder
Currently these are the folders:

* [Healing Macros](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Healing%20Macros) - this macro automate the healing of actors by other actors.
* [NPC Parsers](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/NPC%20Parsers) - these macros automate the character or NPC generation process by importing output from several inline generators and creating a filled-in actor in twodsix
* [Rollable Tables](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Random%20Tables) - these files are rollable tables that can be imported into Foundry
* [Trade Tables](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Trade%20Goods%20Generator) - this macro and associated tables generate a trade goods list with quantities available along with buy/sell prices using a planet's UWP (Universal World Profile)
* [UWP Translator](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/UWP%20Translator) - this macro and corresponding tables generates a simple planet description based on the UWP code.
* [Update Initiative](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Update%20Initiative) - this macro adds a character's tactics skill to its initiative roll (after rolling).  This makes the initiative partially compatible with Cepheus Light rules (it still does not account for leadership).

## How to import
### Import a Macro
1. Open the macro (a file with the extension .js) in GitHub and select the "raw" option in the upper right of the code window
1. Copy all the text (control-a or cmd-a depending on your operating system)
1. Click on a blank item in the macro toolbar in FoundryVTT
1. A "New Macro" window should open - paste the copied text in the "Command" window
1. Select "Script" as the "Type"
1. Type in a helpful name where it Says "New Macro"
1. (optional) Add an icon by clicking on the dice graphic in the upper left corner
1. Select "Save Macro" button

### Import a Rollable Table
1. Open the rollable table file (it will have a format something like "fvtt-RollTable-TableName.json"
1. Select the "raw" option in the upper right of the code window
1. Download the file (file save as) from your browser's menu - this depends on your browser.  Remember the download name and location
1. After the file is downloaded, go to the FoundryVTT screen, select the Rollable Table Icon and click the "Create Table Button"
1. Under name type "temp" and select the folder you want.
1. Close the new popup window
1. Right click the "temp" table icon on the tables list
1. Select "Import Data"
1. Click the browse button and selected the .json file you just downloaded
1. Click the "Import" button
The table will automatically be renamed.  _Note: most of the macros that use a rollable table for data input require an exact table name.  You shouldn't rename the table unless you know how to fix in the macro._

## Specific Macro Descriptions
This section provides a brief description of what the macros do and how to use them.

### Healing Macros
* [heal_GM_or_player.js](https://github.com/xdy/twodsix-foundryvtt/blob/master/user_macros/Healing%20Macros/heal_GM_or_player.js) - This macro lets a character make a medicine check / skill roll to heal a player (first aid).  The player must have a medkit /medical kit.  A successful roll removes player damage per the effect of the roll.  The characteristic order of healing is, 'endurance', 'strength', 'dexterity'.  The "multiplier" constant in the macro is used to adjust the healing amount different rules sets (some rules multiply the effect to calculate the healed damage).  The default multiplier is 1.0 (at line 1).  This value can be changed to suit your rules set.  To run the macro as a GM, you must first target a token (the player being healed) on the current scene. Do this by right clicking the token and select the target button (the bullseye). Next, select the healer by left clicking on that player's token. Run the macro.  To run as the healing player, you just need to target the actor to be healed. _The macro will not work as a player unless you have "owner" permissions on the target._

### NPC Parsers

_to be continued_