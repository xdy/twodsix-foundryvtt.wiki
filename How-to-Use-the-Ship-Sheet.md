## Creating a Ship

In Foundry VTT, create an actor and choose **Ship** as its type. Give it a name and, optionally, choose a folder. Open the ship by clicking its name in the Actors directory.

The ship image and name can be changed on the sheet. The sheet's upper area contains ship data such as displacement, tech level, jump rating, thrust, fuel, hull, armor, and power. Some values are calculated from components when ship auto-calculation is enabled; others are manually maintained.

### Ship summary and power/weight display

The ship summary shows:

- **Displacement:** The ship's maximum mass in dtons. With auto-calculation enabled, this is derived from components marked as the baseline hull; otherwise, it is entered manually.
- **TL:** The ship's tech level.
- **Jump and Thrust:** Drive ratings, calculated from components when auto-calculation is enabled, or entered manually otherwise.
- **Fuel:** Current and maximum fuel are entered manually. Click the fuel label to toggle between refined and unrefined fuel.
- **Overdrive:** A manually controlled checkbox.
- **Hull and Armor:** Current and maximum values are manually maintained. The armor name/description is also editable.
- **Power:** Current power use and maximum generated power.

Click the **Power Management** heading to switch between the power breakdown and the power/weight breakdown.

When auto-calculation is enabled, derived component totals are read-only. When it is disabled, corresponding ship totals can be entered manually. The system setting is **Use Ship Auto Calculations**.

The power breakdown groups power use into systems, M-drive, J-drive, sensors, and weapons. Components with an operational or damaged status are included in power calculations. Components can consume power or generate it; generated power contributes to the ship's maximum available power.

The power/weight breakdown shows system, cargo, fuel, vehicle, and available dtons. Available mass is displacement minus the mass allocated to systems, cargo, fuel, and vehicles. A negative available value indicates that the entered components exceed the ship's displacement.

## Ship Sheet Tabs

- **Positions:** Create ship stations, assign actors, and configure station actions.
- **Crew:** A freeform roster with editable labels and fields for common crew roles.
- **Components:** Manage ship components and their ratings, status, quantity, damage, weight, power, and (when shown) installed cost. The display can use one or two columns depending on the sheet settings.
- **Locker:** Store and manage equipment carried in the ship's locker.
- **Cargo:** Manage cargo components and cargo notes.
- **Finance:** Track common funds, ownership, ship value, mortgage, maintenance, and finance notes. Calculated values depend on the auto-calculation setting.
- **Notes:** Store general ship notes.

## Positions Tab

Positions represent stations such as pilot, sensor operator, captain, or gunner. They can be used for ship combat or any other ship actions the group wants to automate.

Click **+** (Add Ship Position) to create a position. Use its wrench icon to edit it and its trash icon to delete it.

### Position settings

- **Position Name:** Name the station.
- **Order:** Set its order in the Positions tab. Lower values appear first.
- **Travellers:** Assign one or more actors to the position. Travellers and robots are supported. Depending on permissions, add an actor by dragging it from the Actors directory or by using the plus button to choose an actor you own. An actor can be assigned to only one position on that ship at a time. Moving it to another position changes the assignment; removing it from the ship positions unassigns it.
- **Uncrewed Skill Modifier:** When **Uncrewed Position Rolls** is enabled on the ship, this modifier is added to the ship's default uncrewed skill level for this position.

### Allowing uncrewed position rolls

The ship's **Uncrewed Position Rolls** option is available at the bottom of the Positions tab and on the Battle Sheet. Enable it to allow actions when a position has no actors assigned.

Set the ship's **Uncrewed Skill Level** as the default. Each position's **Uncrewed Skill Modifier** is added to that default; it does not override or replace it. The resulting level is:

`ship default skill level + position uncrewed skill modifier`

For example, a ship default of 1 and a position modifier of 2 gives that position an uncrewed skill level of 3.

When an enabled position has no assigned actors, its actions use a temporary, unsaved Traveller representing the ship's crew. The actor has an **Uncrewed Skill** at the effective level above, which is used for skill checks when no matching skill is available. It is not added to the world or saved.

Characteristic modifiers for uncrewed crew are always neutral (**+0**), regardless of the characteristic named in an action formula. When one or more actors are assigned, select an actor for the action; the roll uses that actor's own skills and characteristic modifiers. The ship default and position modifier do not affect rolls made by an assigned actor. When uncrewed rolls are disabled, an actor must be assigned to perform position actions.

The ship sheet indicates when a position will use uncrewed rolls. The Battle Sheet also provides an uncrewed option in the actor selector and displays the effective skill level in its tooltip.

### Position actions

Each position can have multiple actions. Click **+** in the Actions section to add one. Use the action's order to control its position in the list.

- **Name:** The label shown for the action, such as "Electronic Warfare" or "Fire Beam Laser."
- **Macro/Skill:** The command or roll formula for the selected action type.
- **Component to use:** Optionally select a non-cargo component for a Skill Roll, Fire Energy Weapons, or a macro that uses a component.
- **Action Type:** Choose **Chat**, **Skill Roll**, **Fire Energy Weapons**, or **Execute Macro**.

#### Chat

Enter the text to post to chat. To roll a formula, begin the command with `/r` or `/R`. The formula can use the acting actor's roll data with `@` (for example, `@skills.Tactics`) and ship roll data with the `@ship` prefix (for example, `@ship.combatPosition`).

For an uncrewed position, the actor context is the temporary crew actor. It is not a persistent world actor.

#### Skill Roll

Enter a skill name, optionally followed by a characteristic and/or target difficulty:

- `Electronics (Sensors)` uses the skill's normal characteristic and default difficulty.
- `Electronics (Sensors)/INT` specifies the characteristic.
- `Electronics (Sensors) 8+` specifies a target difficulty.
- `Electronics (Sensors)/DEX 8+` specifies both.

Skill names should match the skill's name on the actor. To provide alternatives, separate skill names with `|`. To provide characteristic alternatives, put them after `/` and separate them with `|`. For example:

`Engineering|Mechanic/INT|EDU 8+`

The action chooses the best available skill and characteristic for the assigned actor. Characteristic abbreviations are matched without regard to case. For uncrewed rolls, every characteristic contributes +0, so specifying a characteristic does not add a characteristic modifier.

Difficulty notation is interpreted according to the active ruleset and difficulty settings. Under target-number rules, the selected difficulty sets the target used to calculate effect. Under modifier-based rules, difficulty contributes its ruleset modifier to the roll.

#### Fire Energy Weapons

Enter a skill formula as described above and select the component to use. The characteristic and difficulty are optional. The older `=COMPONENT_ID` syntax is also supported for existing actions.

This action performs the configured roll using the selected component. Automatic damage behavior depends on the system's **Automate Damage Roll on Hit** setting and whether the selected component is an armament.

#### Execute Macro

Enter the name of the macro to run. The macro receives `actor`, `ship`, and `component` as its execution context.

For a crewed position, `actor` is the assigned actor. For an uncrewed position, it is the temporary crew actor. The uncrewed actor has no persistent UUID; changes made to it are not saved and macros should not expect it to be a world actor.

### Using and managing assignments

Once positions and actions are configured, assign actors by dragging them onto a position or using the position's actor controls. If multiple actors are assigned to a position, select the actor to use before clicking an action. If no actor is assigned and uncrewed rolls are enabled, the uncrewed crew is used.

To unassign an actor, remove it from the position using the sheet's actor controls. Do not drag an actor onto the canvas unless you intend to create or move a token there.

## Component Data and Auto-Calculations

Component calculations depend on the ship's displacement. Enter a valid displacement or configure a baseline hull component before relying on calculated weight, power, or cost.

The **Use Ship Auto Calculations** setting controls whether ship totals are derived from component data or entered manually. Components can still display their own derived weight, power, and installed cost when calculations are enabled.

### Component weight

Component weight is calculated from its weight entry and quantity. If **Weight is Percentage?** is enabled, the entered weight is treated as a percentage of the ship's displacement; for example, `10` means 10% of displacement. A valid displacement is needed for percentage-based weight.

For example, if a component has a per-unit weight of 2 dtons and a quantity of 3, its total weight is 6 dtons. Armament quantity controls distinguish total and available amounts, but component weight uses the component quantity.

Mark a hull component as **Is Baseline Hull?** to use it as the displacement source for auto-calculation. Baseline hull weight defines the displacement and is not counted again as carried system weight. If no valid baseline hull displacement is available, the manually entered displacement is used as the fallback.

### Component power

Components can consume or generate power. **Generates Power?** determines which; generated power contributes to maximum power, while consuming components are allocated to their power category.

Power draw is calculated according to the component's power basis:

- **Per unit:** Power draw multiplied by quantity. For armaments, available quantity is used when provided.
- **Per component ton:** Power draw multiplied by component weight.
- **Per hull ton:** Power draw multiplied by ship displacement.

Only components with an operational or damaged status are included in power calculations.

### Component cost

Components support these pricing bases:

1. **MCr per unit:** Price multiplied by total quantity.
2. **MCr per component ton:** Price multiplied by component weight.
3. **MCr per hull ton:** Price multiplied by ship displacement.
4. **MCr per 100 hull tons:** Price multiplied by displacement divided by 100.
5. **Percent of base hull value:** Price as a percentage of the baseline hull value; quantity is not applied.
6. **Percent of base hull value per unit:** Percentage of baseline hull value multiplied by quantity.

Mass-production discounts apply to eligible component costs. Components marked **Exclude from Cost?** are omitted. Vehicle component costs are not included in the ship price.

For a baseline hull, include costs that are part of the hull itself. For example, if the standard hull price is 0.1 MCr per ton and a feature adds 10%, enter 0.11 MCr per ton.

## Battle Sheet

The Battle Sheet is an alternate, compact ship display suited to combat or NPC ships. It shows the same ship actor data in a different layout; switching sheet styles does not create a separate ship or duplicate its data.

The Battle Sheet does not display the normal sheet's auto-calculated summary fields in the same way. Some summary values can be entered directly there; switching back to the standard sheet may cause auto-calculation to display values derived from the components again.

### Open the Battle Sheet

Open the sheet header's configuration menu and choose **Battle Sheet** for **This Sheet**.

### Use the Battle Sheet

Use the actor and action selectors on a position row, then click the position name to perform the selected action. Use the wrench icon to edit the position and its actions. Positions are ordered by their **Order** value rather than by drag and drop.

The Battle Sheet also includes the ship's cargo and component information. Its uncrewed-roll checkbox and default skill level control the same ship settings as the standard Positions tab.

### Battle Sheet display options

- **Color:** The Battle Sheet color can be changed under Display Settings > General when using Twodsix's default style. Scrollbar color is not controlled by this option.
- **Components in the damage window:** Display Settings > Ship can filter component subtypes from the damage window. Cargo is always excluded.
- **Battle Position:** Display Settings > Ship can enable a freeform battle-position field in the Operations area.