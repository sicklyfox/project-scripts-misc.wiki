Sometimes you want to add a different behavior to the game when you perform certain actions. Loot tables are one of the ways you can do this. Loot tables cover things like what mobs drop when you kill them, to what blocks drop when using specific tools, and even what can spawn in different chests as the world generates.

# Grass Loot Table(explained)

This script shows how to make grass blocks drop custom items(in this case, straw from Farmers Delight) when the player uses a specific tool (a knife) on it.
> [!Important]
> This script goes in the Server scripts folder.

## Script Info and Documentation
```js
// sicklyfox.Dev - KubeJS Script
// loot_table_modifications.js
// Version: 1.0
// Description: Modifies loot tables for grass to add custom drops when using specific tools.
```

These are just header comments so people can read what the file is about. They don’t affect the script. They explain:

 - Who made it

 - File name

 - Version number

 - What the script does

This is for me or anyone else who reads the file later. This section is completely optional, but I like to include it as a reminder of the scripts purpose, as well as for any reminders of anything it's dependent on.

### 1. LootJS.modifiers
```js
LootJS.modifiers(event => { ... })
```
This line is where you tell KubeJS:  
_"We want to modify loot tables."_  
Everything inside this function will define how and what items drop.

### 2. Material Chances
```js
const materialChances = { 
        "wooden": 0.02,
        "flint" : 0.03,
        "stone": 0.04,
        "iron": 0.05,
        "diamond": 0.07,
        "netherite": 0.10 }
```
Here we define a mapping of knife material → drop chance.

 - Wooden knives give a 2% chance of straw.

 - Netherite knives give a 10% chance.

This lets us scale the reward based on the tool quality.

### 3. Adding a Loot Modifier
```js
event.addBlockLootModifier("#forge:grass")
```
This tells KubeJS which blocks we want to modify. Using `#forge:grass` applies it to all blocks tagged as grass, not just `minecraft:grass`.
> [!Note]
> If you are using any mods that add more types of grass, you may need to check their block tags to make sure they already have the '#forge:grass' tag. If they don't, you will need to add the tag with a Block tag event yourself.

### 4. Matching the Player’s Tool
```js
.matchMainHand(Item.of("#forge:tools/knives"))
```
We only want this loot to drop if the player is holding a knife in their main hand.

 - '#forge:tools/knives' is a tag, meaning it includes all knives from any mod that uses the tag.

### 5. Calculating the Drop Chance
```js
.setFunction(item => {
    const id = item.id;
    let chance = 0.01;

    for (const [tier, tierChance] of Object.entries(materialChances)) {
        if (id.includes(tier)) {
            chance = tierChance;
            break;
        }
    }
    return { chance: chance, loot: "farmersdelight:straw" }
})
```
### Summary (What This Script Does)

  1. Gets the item ID of the knife (like `minecraft:iron_knife`).

  2. Sets a default chance of 1% in case no match is found.

  3. Loops over `materialChances` to see if the knife’s ID contains a tier (like iron).

  4. If it matches, updates the chance based on the knife material.

  5. Returns the loot object, specifying the item and chance.

## Visual Aid
Included here is a flowchart to help you visualize what this script does.

```mermaid
flowchart TD
    A[GRASS] --> B[KNIFE]

    B -->|With chance| C([STRAW])
    B -->|Otherwise| D([NO DROP])
    D --> E[NO KNIFE]

    %% Styles
    style A fill:#349121,stroke:#000000,stroke-width:2px
    style B fill:#d97d04,stroke:#000000,stroke-width:2px
    style C fill:#349121,stroke:#000000,stroke-width:2px
    style D fill:#a30a17,stroke:#000000,stroke-width:2px
    style E fill:#302c2c,stroke:#000000,stroke-width:2px
```
