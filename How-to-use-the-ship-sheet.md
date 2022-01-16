# Creating and using the Ship sheet - 
In the ‘Actors directory’ of the FoundryVTT UI click on the Create Actor tab. This will open up a new window with options of Name: Type: and Folder: 

Name and Folder are user options and can be as you wish. The Type option gives a drop down of either Character or Ship; you need to choose ship. This will create a new actor in your selected folder.

Left clicking on the name of the new ship will open up the ship sheet

Top left hand corner of the sheet show the ship’s image. This can be changed by clicking on the image or via various modules such as Art Galley or Tokenizer, just as you would for an actor’s Character sheet.

To the right of the image is the name as selected when the sheet was created. This can be edited from the sheet.

Also to the right of the image there are a number of icons 
* Ship Hull
* Fuel
* Armour
* Total Mass
  * Power management Power Used and Max
  * Systems
  * M-Drive
  * J-Drive
  * Sensors
  * Weapons

Below these you will find a tab bar showing:
* Crew
* Components
* Locker
* Cargo
* Finances
* Notes


**Ship Hull:** This shows the current and Maximum Hull points designated to the ship during the build process according to which rule set you have opted for.

**Fuel:**  shows fuel capacity of the ship and current fuel available

**Armour:** Shows the armour value of the hull as defined at ship build and any subsequent modification

**Total Mass:** shows the mass of the ship due to components used during the build

**Power Management:** This shows maximum power available and current usage as defined by the components used the adjacent boxes, Systems, M-Drive, J-Drive, Sensors and Weapons show the power usage of each component as defined by the rule set you have opted for.

## Tabs:
**Positions:** This allows the creation of ship’s stations predominantly, but not limited to, use during ship to ship combat

**Crew:** Shows the crew roster

**Components:** The different component parts of the ship as described in the build process

**Locker:** The ship locker and allow the cataloging of equipment stored in the Ship’s Locker 

**Finance:** A basic text field to allow the tracking of funds

**Notes:** This is a simple text box to allow the GM or player to add reference notes about the given ship

The ship sheet is under review and development and many of these current sections or for tracking purposes only with manual input. The **Positions** tab does enable some automation as described below

## Positions Tab
Clicking on the Positions tab will show a box allowing the creation of a bespoke position/station for the ship’s crew

Click on the +  sign (Add Ship Position) and a new new position will be created

Clicking on the spanner icon will open a new window:

**Position Name:** As it says on the tin, type in chosen name for the position eg Sensor Op, Captain, etc Order: A simple numeric value to show the order of the positions shown on the ship sheet, ie. 1 will be top left , 2 will be top center, 3 top right 

**Travellers:** Ignore this for now, this will populate automatically as you drag and drop the Character

**Actions:** click on the + and it will add a new action. 
* Order is a numeric value again showing position
* Name  (New Action by default) name the action eg Electronic Warfare, Command and Control, Fire Beam Laser
* Macro/Skill Type in the skill name used. This will need to be as typed on the character sheet with the same capital, space etc  eg. Electronics(Sensors) if you add /CHR8+ afte the skill name Electronics (Sensors)/CHR8+ this will default the roll to the stated difficulty level. Ie Average (8+), Electronics (Sensors)/CHR10+ will make it a Difficult roll (10+)
* Action Type drop down list Chat, Skill Roll, Fire Energy Weapon. Select either Skill roll or Fire Energy Weapon

*Components:* this will auto populate from the Component tab and will be used for future development

This process will need to be done for each position. Each position can have single or multiple action and is totally bespoke 

Once positions are created the Character can be dragged to the new position. This will link all actions to the individual character and utilise their skills for the action. 

A position can have more than one Character but a Character can only be at one given position at a time. To remove the Character from the position either drag him/her to another position or to remove totally drag to a neutral area of the ship sheet (do not drag over to the screen/canvas as this will place the token there)


Enjoy!
	

