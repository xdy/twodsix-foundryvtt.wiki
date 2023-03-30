# Using Secondary Armor
Twodsix now has the ability to use damage types and have the secondary armor protection optionally applied based on that damage type.  Both armor and weapons must be configured to take advantage of this secondary armor feature.

## Weapons
First, make certain that the damage type field is visible on weapon sheets with this Item Setting:

<img width="575" alt="Screenshot 2023-03-29 at 9 01 23 AM" src="https://user-images.githubusercontent.com/72580196/228562832-98327f03-ab22-4f9c-8319-e5493efaf129.png">

Then, enter a damage type as a string in the damage type field for the weapon, e.g.

<img width="495" alt="Screenshot 2023-03-29 at 9 03 08 AM" src="https://user-images.githubusercontent.com/72580196/228563320-2ca9d40d-b0ab-4d1e-a8af-62ee97c00113.png">

The string can be multiple words, such as "death ray".  However, only one damage type may be used for weapons. Optionally, you can also add a damage type to the active consumable for the weapon.  If the consumable and weapon both have damage types, the consumable's damage type is used. Otherwise the weapon's damage type is used.  If both are left blank, the calculations ignore damage type.

## Armor
Secondary protection value is only included when the damage type matches one of the protection types for the armor.  To set protection types for armor, enter _comma separated_ strings in the _Secondary Protection Types_ field for the armor.  Note that an armor may have more than one type of secondary protection.  For example below, the armor provides secondary protection for both fire and laser damage types.

<img width="512" alt="Screenshot 2023-03-29 at 9 09 19 AM" src="https://user-images.githubusercontent.com/72580196/228565224-c01be6c0-a732-4b0b-93b6-5e3240da237b.png">


## Applied Damage
When dropping / applying damage to an actor, the net damage applied will consider the secondary armor values.  If there is an _exact_ match between the weapon's damage type and _one_ of the secondary protection types, the secondary armor value is added to the effective armor.  In the below example, the weapon causes fire damage and the armor worn by the target has secondary protection of both fire and laser.  Thus, the secondary protection value (2 in the image) is added to the effective armor value further reducing the damage applied. In this case, the total armor value is greater than the damage, so the actor takes no damage from the attack.

<img width="401" alt="Screenshot 2023-03-29 at 9 16 05 AM" src="https://user-images.githubusercontent.com/72580196/228567311-46220f35-5523-454c-b859-8824074c7d72.png">

