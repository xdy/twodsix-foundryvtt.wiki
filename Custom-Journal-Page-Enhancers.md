# Introduction
Enhancers are special elements on a Journal Page that allow for interactivity.  For example, adding the text (while editing) `[[/r 2d6\]]` will create a button that makes a roll with two, six-sided dice.  Core foundry has many other enhanced features for Journal entries - such as dragging and dropping a link to other objects, actors and tables.  See this page (https://foundryvtt.com/article/journal/) under "Dynamic Document Links."

# Custom Enhancers for Twodsix
Twodsix currently has three custom enhancers that extend the core FVTT capability.  These enhancers are @DisplayTable, @SkillRoll, and @ItemList.
## @DisplayTable
Normal dragging and dropping of a Roll Table onto a Journal Entry page creates a link that opens that table.  The @DisplayTable option will instead display the table in a html formatted table.  For example, displaying one of the compendium macro tables will look like this,

<img width="601" alt="Screenshot 2023-12-08 at 8 42 47 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/d5ba0742-0c20-42cc-8007-4f6d42866f73">

The format for the enhancer is `@DisplayTable[UUID or Table Name]{Text Label}`.  The easiest way to create this display is to drag and drop the table.  You should see a UUID link something like `@UUID[RollTable.u8586ms09wZNqpwN]{Population}`.  Change the @UUID prefix to @DisplayTable: `@DisplayTable[RollTable.u8586ms09wZNqpwN]{Population}`.  Subtables are displayed as the default `@UUID[Rolltable.uuid]{optional description}` link.

## @Table
This enricher creates a button to directly roll a table result without displaying the table.  It has the format `@Table[Rolltable.uuid]{optional description}`.  As per @DisplayTable, the easiest way to create is to drag-drop the table into the editor and replace @UUID with @Table.

## @SkillRoll
The @SkillRoll feature creates a clickable skill roll similar to the way skill rolls work for ship positions (https://github.com/xdy/twodsix-foundryvtt/wiki/How-to-use-the-ship-sheet#positions-tab) except that there are no components to link.  The general format is `@SkillRoll[skill name | alt skill name / CHR #+]{Custom Text}`.  For example, this string `@SkillRoll[Zero-G/DEX 10+]{Zero-G Test}` creates a button label 'Zero-G Test' and rolls a skill check for the Zero-G skill using dexterity characteristic and a difficulty threshold of 10+ (very difficult or difficult - depending on rules).  Note that the characteristic and difficulty terms are optional.  The skill's default values for characteristic modifier and difficulty are used when nothing is specified in the formula. 

If `None` is entered for the skill, the click will make a characteristic roll. The CHR string should be the abbreviation shown on the actor sheet.  So if the characteristic label has been customized, use that custom label in the formula.

For difficulty values that are odd, e.g. 5+, the code chooses the next highest difficulty and adds a custom +1 DM. A player's default character is used for the skill roll actor/context data.  As a GM, the _selected_ character is used for the roll.

## @ItemList
The @ItemList feature creates a drag / droppable list of items that can be added to an actor.  This is a connivence to quickly drop a collection of items (of mixed types) - for example a character package with initial skills and items. The general format is `@ItemList itemRef1, itemRef2, ...`, where 'itemRef' can be an item name or UUID.  For example, `@ItemList Auto Pistol , Cloth, Item.8l6XwFOpHSDCO8tV,Item.pZ8gc26I9shWaAax, Compendium.twodsix.cepheus-deluxe-items.Item.bwjiHCfwS9naDUVy`.  UUID's can be easily accessed from an item sheet by clicking on the passport icon in the header. This copies the fill UUID to the clipboard, which can then be pasted into the JournalEntry. Invalid UUID links will be displayed with the broken link symbol.