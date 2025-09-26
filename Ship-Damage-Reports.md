# Introduction
With the release of Twodsix v6.7, dropping damage generated from a ship weapon (an armament component) can now generate a damage report for the hull, systems and crew of the ship.  Please note that it _does not_ apply the damage to the ship but merely lists the hits to the various systems. The damage rules implementation are for ships and not vessels.  

Legacy ships and components will not work right away without some changes/edits.  You will have to adjust some rules settings, change armament information, and possibly change armor information to fully use this new feature with existing ships and components.  Also, damage rolls made prior to this version will not work as they don't contain all the extra data needed.  

# Example Damage Report
When dropping a damage roll card onto a ship (or its token) a damage report is set to chat listing the hits to each ship component and the crew.  An example report looks like,

<img width="296" height="270" alt="Screenshot 2025-09-24 at 1 24 41 PM" src="https://github.com/user-attachments/assets/1dedbea4-ba4e-4042-9229-3e6a1b1beea4" />

# Ruleset Settings
For this feature, two new settings (under Advanced Settings -> Ship) have been added so that users can customize to something compatible with their own system.

<img width="657" height="299" alt="Screenshot 2025-09-25 at 3 10 13 PM" src="https://github.com/user-attachments/assets/0cc5c0d7-cc89-494f-8fda-b6ae9153323a" />

## Ship Weapon Type Setting
The first new setting defines the allowed weapon types for armaments.  The options are CE, CD, or CT.  This setting selects the valid list of weapons types that can be selected.  
### CE (Cepheus Engine)
The CE option follows the Cepheus Engine rules.  The valid options look like 

<img width="146" height="259" alt="Screenshot 2025-09-24 at 12 15 59 PM" src="https://github.com/user-attachments/assets/50b3ed2d-424e-40ca-babd-e5ce01c9f072" />

### CD (Cepheus Deluxe)
The CD options is compatible with Cepheus Deluxe, Cepheus Deluxe Extended Edition, and Cepheus Light.  The valid options are:
 
<img width="158" height="243" alt="Screenshot 2025-09-24 at 12 18 34 PM" src="https://github.com/user-attachments/assets/00977fa0-79ee-464e-b4ff-006d735ad24b" />

Note that missiles for CD have been listed separately even though the penetration matrix does not list them separately.  The system converts them to either light or intermediate, as appropriate.  

### CT (Classic Traveller)
The CT (Classic Traveller) weapons options are,

<img width="128" height="123" alt="Screenshot 2025-09-24 at 12 22 56 PM" src="https://github.com/user-attachments/assets/d32514bc-e3e9-4693-9d72-52aba76bf310" />

### Alpha Cephei
The AC options are,

<img width="185" height="332" alt="Screenshot 2025-09-25 at 3 12 38 PM" src="https://github.com/user-attachments/assets/9433a94a-3cae-44ec-838f-84941deb193a" />

### Selecting a Weapon Type on the Armament Sheet
After making this selection, all armament ship components will now need to select an option from a new Weapon Type field on the armament sheet. For example,

<img width="542" height="623" alt="Screenshot 2025-09-24 at 12 26 29 PM" src="https://github.com/user-attachments/assets/41deab62-cb21-4691-83b0-b01f44ca1148" />

_Any pre-existing armaments (either as items or on ships) will need to have this field updated as there is no migration possible._

## Rules for handling ship damage
There are several options for how damage is calculated to ships for this setting

<img width="620" height="268" alt="Screenshot 2025-09-25 at 3 13 31 PM" src="https://github.com/user-attachments/assets/779b4b36-160a-442f-8107-af91d40312aa" />

* Components damaged - this option implements rules per Cepheus Engine.  The damage roll is converted to a number of single, double and triple hits to various ship components.  Armor reduces the damage.
* Hull damage with critical - this setting implements damage mostly to the hull (after subtracting armor).  For critical attacks (effect >= 6), or when hull damage would cross below a major threshold (e.g. 90%, 80%, 70%...) a critical hit is generated.  Users playing MgT2e might find this setting more compatible.
* Hull only - only the hull of the ship is damaged (subtracting the current armor value first)
* Surface or Internal - This method implements the method used by several Stellagama Publishing products (e.g. Cepheus Deluxe, Cepheus Light, etc.).  A successful attack is referenced to a penetration matrix and the type of hit is selected (i.e. surface, internal, critical, destroyed).  After the hit type is selected, the location randomly selected. For this option, the armor label used for the ship becomes very important.  Somewhere in the armor label, you must list the armor type, either _unarmored_, _light_, _heavy_, or _massive_ (if Twodsix has localized terms for these armor types, use those instead).  The system does not adjust armor type based on ship size (displacement) so the value used should be the effective one.
* Classic Traveller - hits are processed through single lookup table (Hit Locations).  No rules for radiation damage.
* Alpha Cephei - This option implements the AC rules for ship damage by looking up individual hits on a location table.  Armor gates damage rather than reducing it. Note that Crew critical hits are displayed as having the maximum number of hits for a component.
* Cepheus Universal - This damage mechanism translates damage to a number of hull and component hits.  There are no defined rules for radiation hits.  Screen mechanics haven't been implemented.

### The Increased Importance of the Armor and Hull Fields on the Ship Sheet
For this new feature, it is important to use the armor and hull fields on the ship sheet in specific ways. 

<img width="207" height="141" alt="Screenshot 2025-09-24 at 1 14 40 PM" src="https://github.com/user-attachments/assets/81c2d02f-1c36-4cb0-a0c2-b73f48c06fe5" />

The hull values (current - top and, maximum - bottom) become important for using the Hull Damage with Critical as critical are added for each damage threshold (i.e. each 10%). So manually updating the current hull value is necessary between applying attacks.  Also, The armor description filed is important when using Surface or Internal ship damage rules.  The description box must contain one of the armor descriptors (either _unarmored_, _light_, _heavy_, or _massive_). Finally the armor current value will reduce incoming damage by that amount (e.g. a current hull value of 5 will reduce the incoming damage by 5 hits).  Any damage to the armor will need updated between attacks.

# Limitations
* There isn't yet a way to have Meson weapons bypass/reduce armor with the "Surface or Internal" damage rules.
* It isn't feasible to make a migration for existing armament components so that weapon type is correct.  So, each existing armament will need to be adjusted by the ship owner/GM to make this new feature work.
* Ship damage listed is not automatically applied to the ship.
* Systems might be damaged multiple times.  These aren't combined into a consolidated list to account for cases where there may be duplicate or redundant systems and/or where the sequence of the damage is important.
* Note that location rolls are not shown on the chat log, just the results.  Also, the internal javascript random generator is used rather than Foundry's to speed up the code and not swamp the chat log.
* Shields are not implemented for Surface or Internal damage rules or Screens for CU.
* Damage resistances or offsets for very large vessels not implemented.