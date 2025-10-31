# Using Secondary Armor
Twodsix now has the ability to use damage types and have the secondary armor protection optionally applied based on that damage type.  Both armor and weapons must be configured to take advantage of this secondary armor feature.

## Weapons
First, make certain that the damage type field is visible on weapon sheets with this Item Setting:

<img width="575" alt="Screenshot 2023-03-29 at 9 01 23 AM" src="https://user-images.githubusercontent.com/72580196/228562832-98327f03-ab22-4f9c-8319-e5493efaf129.png">

Next, check that the list of damage types covers the rules you are using under Ruleset Settings
The values for this setting should be _comma separated_.

<img width="577" alt="Screenshot 2023-04-05 at 3 18 07 PM" src="https://user-images.githubusercontent.com/72580196/230200190-3999af78-1ebc-4d97-8727-228be44dee7f.png">

The default list is: "Ballistic, Bludgeoning, Corrosive, EMP, Energy, Fire, Laser, Piercing, Poison, Plasma, Psionic, Rad, Slashing, Smoke, Stun". The types can be multiple words, such as "Death Ray".  If you make this field a blank and then reload the world, it will reset to the default list.

Then, select a damage type in the damage type field for the weapon, e.g.

<img width="528" alt="Screenshot 2023-04-05 at 3 20 43 PM" src="https://user-images.githubusercontent.com/72580196/230201031-2976c903-d46a-4ac5-afa4-8ae01062136e.png">

Only one damage type may be used for weapons. Optionally, you can select a damage type for the active consumable (the magazine).  If the consumable and weapon both have damage types, the consumable's damage type is used. Otherwise the weapon's damage type is used.  If both are left blank, the calculations ignore damage type.

## Armor
Secondary protection value is only included when the damage type matches one of the protection types for the armor.  To set protection types for armor, use the multi-select field for the armor.  Note that an armor may have more than one type of secondary protection (use cmd/cntl to select more than one option).  For example below, the armor provides secondary protection for both fire and laser damage types.

<img width="520" alt="Screenshot 2023-04-05 at 3 26 25 PM" src="https://user-images.githubusercontent.com/72580196/230202768-8aba6303-58a7-4cc6-8b00-b3c917b8a92d.png">


## Applied Damage
When dropping / applying damage to an actor, the net damage applied will consider the secondary armor values.  If there is a match between the weapon's damage type and _one_ of the secondary protection types, the secondary armor value is added to the effective armor.  In the below example, the weapon causes fire damage and the armor worn by the target has secondary protection of both fire and laser.  Thus, the secondary protection value (2 in the image) is added to the effective armor value further reducing the damage applied. In this case, the total armor value is greater than the damage, so the actor takes no damage from the attack.

<img width="401" alt="Screenshot 2023-03-29 at 9 16 05 AM" src="https://user-images.githubusercontent.com/72580196/228567311-46220f35-5523-454c-b859-8824074c7d72.png">

# Display of Primary and Secondary Armor on Actor Sheets
## Options for Traveller Sheet
There are multiple ways to display the primary and secondary armor values on the Traveller actor sheet. This setting under Advanced Settings -> Damage determines whether these armor values are the sum of all layers work or the maximum value across the layers.

<img width="654" alt="Screenshot 2024-03-11 at 11 49 05 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/84bc836d-2d4e-4e33-9ace-37b1e428968f">

The default display of armor values is the primary armor and the _incremental_ secondary armor value.  It might look like 

<img width="188" alt="Screenshot 2024-03-11 at 11 54 21 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/e66e451a-31d0-461a-8f77-2b842f641ece">

where the primary armor value is "6" (all damage is reduced by six) and the secondary armor reduces damage by an additional two if the damage type is corrosive (as shown in the tooltip). So if the damage is corrosive, the total reduction would be eight.  The "plus" sign indicates that the secondary damage is _additive_ to the primary value.  Some have found this display confusing, so there is a display option to show the primary and total armor value instead.  This display options is under Display Settings -> Actor.

<img width="655" alt="Screenshot 2024-03-11 at 11 59 27 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/a97f6d11-ef00-4183-888d-e700815d07f8">

It results in the following display for the same actor as previously, but note that the second number followed by the '/' is the potential total value and not the incremental value for secondary armor. Also, this display mode is disabled when using armor that protects a fraction of the damage (armor values less than one).

<img width="173" alt="Screenshot 2024-03-11 at 12 00 49 PM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/3bd0d0ab-f980-419a-88fc-31dd4d90afbb">

## Notes
* When wearing multiple layers, it is possible that the total might be higher than is possible to actually encounter during combat.  Note that the damage calculations are calculated for a specific damage type and should follow the rules.  _The display on the actor sheet can't show all the potential possibilities where multiple layers are worn and thus should be seen as indicative only._

* Since Robot and Animal sheets use a direct input of the primary and secondary armor values (not calculated from the armor worn), these armor values are always shown as incremental (using the plus).
