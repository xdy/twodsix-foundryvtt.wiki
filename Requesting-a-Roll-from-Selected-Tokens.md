# Overview
This addition to the Foundry VTT Token Control menu allows the GM to request a roll of a specific type to all players with selected tokens.  Roll settings are pre-selected by the GM and the user just needs to hit a button in chat to make the particular roll.  A chat message appears to only the players whose token has been selected.  If a selected token does not have an active player controlling it, the GM can make the roll. Only the GM can see this menu button.

# How to Use
1. Select the tokens to roll in the active scene.
2. Press the request roll button.

<img width="211" alt="Screenshot 2023-05-05 at 10 47 58 AM" src="https://user-images.githubusercontent.com/72580196/236505881-e7282cbb-753e-4d0f-99cc-791a0bd87e6b.png">

3. A pop-up menu will appear

<img width="401" alt="Screenshot 2023-05-05 at 10 33 44 AM" src="https://user-images.githubusercontent.com/72580196/236502715-eea3c7cf-ef28-4576-aeed-201aea7c7937.png">

4. As the GM select the appropriate roll parameters.
* The first box, "Character Names" shows all names of the actors selected.  Valid actor types are Travellers, Animals, and Robots.  The GM can unselect any actors before submitting the request.
* The second box defines the roll parameters as any other roll. By changing the Mode, the GM can control what part of the results are public.  These modes are the standard Foundry VTT modes.  For example, a "GM Blind" roll sends the roll results only to the GM and no players.  See https://foundryvtt.com/article/dice/ for more detail of these types.

5. Select the roll modifiers.  Here the GM selects the specific of the roll.
* The Skill Name box allows the GM to optionally select a skill name from a consolidated list of all the skills from the selected tokens.  If none of those skills are desired for the check, select untrained.  Note that the roll will default to untrained if a selected actor does not have that skill. "---" is for no skill to be used.
* The second box defines the characteristic to be used.  If a skill is selected, this will override the skill's default characteristic setting.  Choosing "---" is for no characteristic modifier to be used.  If a skill is selected but the characteristic is set to "---", the skill's default characteristic will be used for the roll.
* The other modifier box is for custom/situational DM's
* Note that if a skill is not selected but a characteristic is selected, the roll will be a characteristic check.  If neither a skill nor characteristic is selected, the roll will be a straight, 2d6 roll.
6. Click the request a roll button.
7. A whispered message will appear to only those players (and the GM) who are active and where the GM selected their token form the active scene.

<img width="309" alt="Screenshot 2023-05-05 at 10 57 26 AM" src="https://user-images.githubusercontent.com/72580196/236507930-abcd6af5-781e-4258-b75c-15cb51963e7b.png">

8. The player simply needs to press the dice button on the chat message to make the requested roll. This will make the roll for all their controlled actors that were selected. no need to press the button multiple times.  _Which players or GM owns an actors is determined at the time the GM requests the roll.  So if actor/token ownership has changed, the request should be resent._  Note that the players don't see a pop-up allowing them to set any of the roll parameters; and depending on the Roll mode, they may or may not see a chat message with the results of their roll.

<img width="304" alt="Screenshot 2023-05-05 at 10 59 06 AM" src="https://user-images.githubusercontent.com/72580196/236508291-c196db42-b7ba-4d8b-8078-b30225784d3e.png">


