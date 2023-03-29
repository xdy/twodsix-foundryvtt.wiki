# Using Secondary Armor
Twodsix now has the ability to use damage types and have the secondary armor protection optionally applied.  Both armor and weapon must be configured to take advantage of this feature.

## Weapons
First, make certain that the damage type field is visible on weapon sheets with this Item Setting:

<img width="575" alt="Screenshot 2023-03-29 at 9 01 23 AM" src="https://user-images.githubusercontent.com/72580196/228562832-98327f03-ab22-4f9c-8319-e5493efaf129.png">


Then enter a damage type as a string in the damage type field for the weapon, e.g.

<img width="495" alt="Screenshot 2023-03-29 at 9 03 08 AM" src="https://user-images.githubusercontent.com/72580196/228563320-2ca9d40d-b0ab-4d1e-a8af-62ee97c00113.png">
The string can be multiple word, such as "death ray".  If the damage type is left blank, the calculations ignore damage type.

Optionally, you can also add a damage type to the active consumable for the weapon.  If the consumable and weapon both have damage types, the consumable's damage type is used.

## Armor
Secondary protection value is only included when the damage type matches one of the protection types for the armor.  To set protection types, enter _comma separated_ strings in the Secondary Protection types field for the armor.  Note that an armor may have more than one type of protection.  For example below, the armor provides secondary protection for both fire and laser damage types.

<img width="512" alt="Screenshot 2023-03-29 at 9 09 19 AM" src="https://user-images.githubusercontent.com/72580196/228565224-c01be6c0-a732-4b0b-93b6-5e3240da237b.png">
