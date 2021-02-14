# User Macro Description and Discussion
The folder [user_macros](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros) contains a series of script macros that can be run inside of foundry.  These macros extend or add utilities to help the GM or player.  Each subfolder of the [user_macros](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros) directory holds associated macros and rollable tables associated with different functionality.  

## Organization
Currently these are the folders:

* [Healing Macros](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Healing%20Macros) - this macro automate the healing of actors by other actors.
* [NPC Parsers](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/NPC%20Parsers) - these macros automate the character or NPC generation process by importing output from several inline generators and creating a filled-in actor in twodsix
* [Rollable Tables](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Random%20Tables) - these files are rollable tables that can be imported into Foundry
* [Trade Tables](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Trade%20Goods%20Generator) - this macro and associated tables generate a trade goods list with quantities available along with buy/sell prices using a planet's UWP (Universal World Profile)
* [UWP Translator](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/UWP%20Translator) - this macro and corresponding tables generates a simple planet description based on the UWP code.
* [Update Initiative](https://github.com/xdy/twodsix-foundryvtt/tree/master/user_macros/Update%20Initiative) - this macro adds a character's tactics skill to its initiative roll (after rolling).  This makes the initiative partially compatible with Cepheus Light rules (it still does not account for leadership).

## How to import
### Import a Macro
1. open the macro (a file with the extension .js) in GitHub and select the "raw" option in the upper right of the code window.
1. copy all the text (control-a or cmd-a depending on your operating system)
1. click on a blank item in the macro toolbar in FoundryVTT
1. A "New Macro" window should open - paste the copied text in the "Command" window
1. Select "Script" as the "Type"
1. Type in a helpful name where it Says "New Macro"
1. (optional) Add an icon by clicking on the dice graphic in the upper left corner
1. Select "Save Macro" button