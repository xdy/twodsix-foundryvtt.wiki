# Overview
This TWODSIX feature adds a button to the Foundry VTT Token Control menu so that the GM may request a roll of a specific type to all players with selected tokens.  The roll settings are pre-selected by the GM, and the user just needs to click a button in chat message to make the particular roll.  The chat message appears to only the players whose token(s) has been selected.  If a selected token does not have an active player controlling it, the GM can make the requested roll. Only GM's can see this token control button.

# How to Use
1. Select the tokens to roll from the active scene.
2. Press the request roll button.

<img width="211" alt="Screenshot 2023-05-05 at 10 47 58 AM" src="https://user-images.githubusercontent.com/72580196/236505881-e7282cbb-753e-4d0f-99cc-791a0bd87e6b.png">

3. A pop-up menu will appear

<img width="401" alt="Screenshot 2023-05-05 at 10 33 44 AM" src="https://user-images.githubusercontent.com/72580196/236502715-eea3c7cf-ef28-4576-aeed-201aea7c7937.png">

4. As the GM, select the appropriate roll parameters.
* The first box, "Character Names" shows all names of the actors selected.  Valid actor types are Travellers, Animals, and Robots.  The GM can unselect any actors before submitting the request.
* The second box defines the roll parameters, similar to any other roll in TWODSIX. By changing the Mode, the GM can control what part of the results are public.  These modes are the standard Foundry VTT modes.  For example, a "GM Blind" roll sends the roll results only to the GM and not to the players (even the one making the roll).  See https://foundryvtt.com/article/dice/ for more detail of these roll types.

5. Select the roll modifiers.  Here the GM selects the specifics of the roll.
* The Skill Name box allows the GM to optionally select a skill name from a consolidated list of all the skills from the selected tokens.  If none of those skills are desired for the roll, select Untrained.  Note that the roll will default to Untrained if a selected actor does not have that skill. "---" is for no skill to be used.
* The second box defines the characteristic to be used.  If a skill is selected, this will override the skill's default characteristic setting.  Choosing "---" is for no characteristic modifier to be used.  If a skill is selected but the characteristic is set to "---", the skill's default characteristic modifier will be used for the roll.
* The other modifier box is for custom/situational DM's
* Note that if a skill is not selected but a characteristic is selected, the roll will be a characteristic check.  If neither a skill nor a characteristic is selected, the roll will be a straight, 2d6 roll.
6. Click the request a roll button.
7. A whispered message will appear only to those players (and the GM) who are active and where the GM selected their token from the active scene.

<img width="309" alt="Screenshot 2023-05-05 at 10 57 26 AM" src="https://user-images.githubusercontent.com/72580196/236507930-abcd6af5-781e-4258-b75c-15cb51963e7b.png">

8. The player simply needs to press the dice button on the chat message to make the requested roll. This will make the roll for _all_ their controlled actors that were selected. No need to press the button multiple times.  _Which players (or GM) owns an actor is determined at the time the GM requests the roll.  So if actor/token ownership has changed, the request should be resent._  Note that the players don't see a pop-up allowing them to set any of the roll parameters; and depending on the Roll mode, they may or may not see a chat message with the results of their roll.

<img width="304" alt="Screenshot 2023-05-05 at 10 59 06 AM" src="https://user-images.githubusercontent.com/72580196/236508291-c196db42-b7ba-4d8b-8078-b30225784d3e.png">

# Item Rolls
As of v6.5, roll requests can now specify an item for the roll.  The item types are restricted to augments, computers, weapons, equipment and tools; and only _one_ token can be selected.  If more than one target token is selected, then request roll doesn't allow an item to be selected. Please note that changing the skill or item will change the skill's roll settings to the default for the first selected token (i.e., difficulty, type, and characteristic modifier). If a skill is also selected after selecting an item, that skill setting will _override_ the item's associated skill. With weapons, the player will still see a pop-up to roll so that target modifiers may be adjusted.

<img width="366" height="528" alt="Screenshot 2025-08-04 at 8 15 00 AM" src="https://github.com/user-attachments/assets/7d56fc0c-4d9f-425c-a2a7-8ec17f6d2d1c" />

