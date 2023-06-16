# Intro
There are several ways to apply damage/healing to an actor that is either a Traveller, Animal or Robot.  Ships and vehicle damage require manual adjustment of the actor sheet due to the diversity of damage mechanisms in the rules sets. Note that also the damage characteristics vary by rules set as well.  To simply for this page, we will focus on the three physical characteristics (STR, DEX, END) in the examples.  For rules where there are other damage stats (e.g. Cepheus Deluxe with Stamina and Lifeblood), the same principles apply.

# Editing the Actor Sheet
Editing the damage fields on actor sheet is the most direct way to apply damage / healing.  All characteristics have at least two values, a base value (the value when the actor is 100% healthy) and a damage value (shown in a red font is the amount of damage that characteristic has sustained).  The image below shows the standard stats block.  STR (strength) has a base value of 6 with 1 point of damage.  The resulting modifier is -1 for that characteristic. Similarly, DEX has a base value of 7 with 2 points of damage (the resulting modifier is also -1).

<img width="267" alt="Screenshot 2023-06-16 at 7 48 16 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/7f6a56dd-00ca-4eab-ad9d-71c037b5227b">

To add an additional 2 points of damage to the STR characteristic, change the red number 1 to a 3.

# Dropping a Damage Card
When a successful roll results from a weapons skill check (when the automatic roll damage setting is set to true) or damage is rolled manually from a the weapons listing on the player sheet (by clicking on the damage field in the listing), a damage card appears in chat.  An example is,

<img width="284" alt="Screenshot 2023-06-16 at 7 59 28 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/2bb28125-18b2-4e41-ab6e-0c7b4e8fc38f">

This card holds all the data necessary to apply damage to an actor.  Simply drag and drop the red box onto an open actor sheet and a dialog should appear with information on how to apply the damage.  If you don't want to see the dialog but just have the damage automatically applied, hold the shift key while dragging and dropping.

You can also drag and drop damage onto a actor token when this experimental setting is enabled.

<img width="580" alt="Screenshot 2023-06-16 at 8 05 40 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/70ece819-5021-4e8e-991c-33202989fa70">

# Editing Token Hits Value
If you right-click a token, an interface menu appears as shown below.
 
<img width="84" alt="Screenshot 2023-06-16 at 8 07 57 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/9fb3bd07-5f25-4eab-b1e0-ed158d477b4f">

The box below the token image is the "hits" field, which is the sum of all the damage characteristics mine the current damage.  It is the number of hit point the actor can sustain without dying.  In the image above, the token has 27 hit points left.  To add damage to the actor, click in the hits box and type in a negative number, e.g. -5.  This will subtract this many hit points from the various damage characteristics. Note that this is done automatically so no damage dialog will appear.  To heal the actor, enter a number preceded by a plus sign, e.g. +6.  A value of +6 will heal the actor by six points.

# Chat Card Context Menu
