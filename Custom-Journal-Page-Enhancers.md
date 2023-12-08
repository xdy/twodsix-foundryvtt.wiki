# Introduction
Enhancers are special elements on a Journal Page that allow for interactivity.  For example, the entry while editing `[[/r 2d6\]]` will create a button that makes a roll with two six-sided dice.  Core foundry has many other enhanced features for Journal entries - such as dragging and dropping a link to other objects, such as actors and tables.  See this page (https://foundryvtt.com/article/journal/) under "Dynamic Document Links."

#Custom Enhancers for Twodsix
Twodsix currently has two custom enhancers that extend the core FVTT capability.  These enhancers are @DisplayTable and @SkillRoll.
## @DisplayTable
Normal dragging and dropping of a Roll Table onto a Journal Entry page creates a link that opens that table.  The @DisplayTable option will instead display the table in a html formatted table.  For example, displaying one of the compendium macro tables will look like this,

<img width="601" alt="Screenshot 2023-12-08 at 8 42 47 AM" src="https://github.com/xdy/twodsix-foundryvtt/assets/72580196/d5ba0742-0c20-42cc-8007-4f6d42866f73">

The format for the enhancer is `@DisplayTable[UUID or Table Name]{Text Label}`.  The easiest way to create this display is to drag and drop the table.  You should see a UUID link something like `@UUID[RollTable.u8586ms09wZNqpwN]{Population}`.  Change the @UUID prefix to @DisplayTable: `@DisplayTable[RollTable.u8586ms09wZNqpwN]{Population}`


## @SkillRoll