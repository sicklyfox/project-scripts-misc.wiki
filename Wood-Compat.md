
When it comes to modifying recipes, sometimes it may take a lot of time and effort to do it manually, especially if any mods you may have installed add extra items that match your conditions for whatever recipes you may be working on. For most items, this wouldn't be a problem, but if you use a worldgen mod like Regions Unexplored or Biome's O' Plenty, you suddenly have a lot of different wood types. The script I'll be using in this example does have in-line comments, but I'll be doing a more in depth explanation here.  
> [!Note]
> I may add blacklisting for mod IDs and specific items to this script, as there are some mods that have different methods for their woods by default.


# Harder Planks Script (Explained)

This script changes how planks are crafted. Instead of being able to craft 4 planks from logs in a crafting table, players must now use an axe with the logs in a crafting table to get 2 planks. It works for both vanilla and modded woods.

> [!Important]
> This script goes in the Server scripts folder, and requires custom item tags to work.

## Script Info & Documentation

```js
// sicklyfox.Dev - KubeJS Script
// harder_planks.js
// Version: 1.2
// Description: Automatically generates chopping recipes for all wood types into planks using any axe.
/*
  Automatic Wood Chopping Recipes for KubeJS
  -------------------------------------------
  This script automatically generates shapeless "chopping" recipes for all types
  of wood blocks (logs, stems, wood, hyphae, and their stripped variants) into their respective planks.

  Key Features:
  - Works with vanilla and modded woods
  - Supports logs, stems, wood blocks, hyphae, and stripped variants
  - Removes original plank crafting recipes (both shaped and shapeless)
  - Uses tags (#kubejs:<wood>_logs_all) instead of hardcoded lists
  - Logs detailed info to console for debugging
  
  Note: This script uses tags created in tags/item_tags.js
*/
```
These are just header comments so people can read what the file is about. They don’t affect the script. They explain:

 - Who made it

 - File name

 - Version number

 - What the script does

The long `/* ... */` block explains the script’s purpose, features, and notes. This is for me or anyone else who reads the file later. This section is completely optional, but I like to include it as a reminder of the scripts purpose, as well as for any reminders of anything it's dependent on.
## Step by Step
**1. Console Log at Script Load**  
```js
console.info("[Chopping] Loading Harder Planks recipes")
```
This writes a message into the server console when the script loads.
Useful for debugging, so you know when this script is running.

**2. Hooking into Recipe Events**  
```js
ServerEvents.recipes(event => {
```
 - ServerEvents.recipes is a KubeJS event hook.

 - It runs whenever the game is loading all crafting recipes.

 - The event parameter is the object you use to add, remove, or modify recipes.

So, everything inside this function happens at recipe load time.

**3. Helper Function: chopping**  
```js
function chopping(output, input) {
  console.info(`[Chopping] Registering recipe: ${output} from ${input}`)
  event.shapeless(output, [input, "#minecraft:axes"])
       .damageIngredient("#minecraft:axes")
}
```
This is a custom helper function to make the script cleaner.

 - `output` → what item you get (e.g., `2x minecraft:oak_planks`)

 - `input` → what goes in (e.g., `#kubejs:oak_logs_all`)

Inside:

 - `event.shapeless(output, [input, "#minecraft:axes"])` → makes a shapeless recipe where you combine a log + any axe to get planks.

 - `.damageIngredient("#minecraft:axes")` → makes the axe lose durability when used.

The console log line tells you what recipe got registered.

**4. Tracking Processed Woods**  
``` js
let processed = new Set()
```
This makes a set (a list of unique things) to remember which wood types have already been handled. This prevents duplicate recipes if multiple variants of a wood are found. If this isn't included, there's a good chance of getting duplicated recipes for at least the vanilla items.

**5. Looping Over All Items**  
```js
Ingredient.all.itemIds.forEach(itemId => {
```
 - `Ingredient.all.itemIds` → gives a list of all item IDs in the game (including modded items).

 - The script checks each item to see if it’s a log, wood, stem, or hyphae.

**6. Filtering Logs & Variants**  
```js
if (itemId.match(/(^|:)stripped_?.*(_log$|_logs$|_stem$|_stems$|_wood$|_hyphae$)/)) {
```
This checks each item ID with a regular expression (pattern matcher).

It looks for items that:

 - Start with "stripped_" (optional)

 - End with _log, _logs, _stem, _stems, _wood, or _hyphae

That means: logs, stems, wood blocks, hyphae, and stripped versions.

**7. Extracting the Wood Type**  
```js
let ns = itemId.split(':')[0]
let baseName = itemId.replace(/^.*:/, '')

let woodType = baseName
  .replace(/^stripped_/, '')
  .replace(/_logs?$/, '')
  .replace(/_stems?$/, '')
  .replace(/_wood$/, '')
  .replace(/_hyphae$/, '')
```
 - `ns` → namespace (e.g., `minecraft`, `biomesoplenty`, etc.)

 - `baseName` → the item name without the namespace

Then it removes parts like "stripped_", "_logs", "_wood", etc.  
Result: just the wood type name (oak, spruce, cherry, etc.).

**8. Build Related Item & Tag Names**  
```js
let plankItem = `${ns}:${woodType}_planks`
let logTag = `#kubejs:${woodType}_logs_all`
```
 - `plankItem` → expected plank item (e.g., `minecraft:oak_planks`)

 - `logTag` → the custom tag (created in another script) that includes all logs for that wood.

Example:  
If `woodType = "oak"`,  
then `plankItem = "minecraft:oak_planks"`  
and `logTag = "#kubejs:oak_logs_all"`  

**9. Avoiding Duplicates**  
```js
if (processed.has(`${ns}:${woodType}`)) return
processed.add(`${ns}:${woodType}`)
```
If this wood type was already processed, skip it. Otherwise, mark it as done._(this stems back to **4**)_

**10. Safety Checks**  
```js
if (!Item.exists(plankItem)) {
  console.warn(`[Chopping] WARNING: Found ${itemId} but no matching planks (${plankItem}) exist!`)
  return
}

if (Ingredient.of(logTag).stacks.empty) {
  console.warn(`[Chopping] Skipping ${woodType}, no logs found in ${logTag}`)
  return
}
```
 - If no plank item exists, warn and skip.

 - If the log tag is empty (no logs registered), warn and skip.

This prevents crashes or broken recipes if a mod adds weird woods.

**11. Removing Old Crafting Recipes**  
```js
console.info(`[Chopping] Removing vanilla crafting recipes for: ${plankItem}`)
event.remove({ type: "minecraft:crafting_shaped", output: plankItem })
event.remove({ type: "minecraft:crafting_shapeless", output: plankItem })
```
This removes the original recipes where logs → planks in a crafting table.
Now the only way to get planks is shapeless crafting with an axe.

**12. Adding the New Shapeless Recipes**  
```js
chopping(`2x ${plankItem}`, logTag)
```
 - Uses the helper function from **3**.

 - Makes a recipe:
     - Input: any log from the tag + an axe
     - Output: 2 planks

**13. Final Log**  
```js
console.info("[Chopping] Loaded Harder Planks recipes")
```
Just a debug message so you know the script finished successfully.


### Summary (What This Script Does)

1. Looks at every item in the game.

2. Finds all wood-related blocks (logs, stems, wood, hyphae, stripped variants).

3. Figures out the correct plank item for each wood type.

4. Removes the normal crafting recipes for planks.

5. Adds new shapeless chopping recipes:

    - Log + any axe → 2 planks

    - Axe takes durability damage

6. Works with vanilla and modded woods, as long as tags are set up.

7. Logs everything it’s doing to the console for easy debugging.

## Visual Aid

Included here is a flowchart to help you visualize what this script does. Green is for yes, red is for no, and orange is for the looping process.

```mermaid
flowchart TD
  A[Script Loads]
  B[Loop through all items]
  J[Script Finished]
  C{Is item a log/stem/wood/hyphae?}
  D[Extract wood type]
  E{Planks item exists?}
  F[Skip this wood type]
  G{Logs tag contains items?}
  H[Remove old crafting recipes]
  I[Add chopping recipe: log + axe → 2 planks]

  A --> B
  B -->|no items left| J
  B --> C
  C -->|no| B
  C -->|yes| D
  D --> E
  E -->|no| F
  E -->|yes| G
  F --> B
  G -->|no| F
  G -->|yes| H
  H --> I
  I --> B

  %% Node classes
  classDef start fill:#b2f2bb,stroke:#2b8a3e,stroke-width:2px,color:#000;
  classDef terminal fill:#b2f2bb,stroke:#2b8a3e,stroke-width:2px,color:#000;
  classDef decision fill:#ffe066,stroke:#e67700,stroke-width:2px,color:#000;
  classDef process fill:#74c0fc,stroke:#1c7ed6,stroke-width:2px,color:#000;
  classDef skip fill:#ffa94d,stroke:#d9480f,stroke-width:2px,color:#000;

  class A start
  class B,D,H,I process
  class J terminal
  class C,E,G decision
  class F skip

  %% Colored edges (yes = green, no = red)
  %% C --> yes --> D
  linkStyle 4 stroke:#28a745,stroke-width:2px

  linkStyle 5 stroke:#28a745,stroke-width:2px

  %% E --> yes --> G
  linkStyle 7 stroke:#28a745,stroke-width:2px  

  %% G --> yes --> H
  linkStyle 10 stroke:#28a745,stroke-width:2px  

  linkStyle 11 stroke:#28a745,stroke-width:2px
  %% B --> no items left --> J
  linkStyle 1 stroke:#dc3545,stroke-width:2px   

  %% C --> no --> B
  linkStyle 3 stroke:#dc3545,stroke-width:2px   

  %% E --> no --> F
  linkStyle 6 stroke:#dc3545,stroke-width:2px   

  %% G --> no --> F
  linkStyle 9 stroke:#dc3545,stroke-width:2px   

  %% F --> cycle --> B
  linkStyle 8 stroke:#dc9435,stroke-width:2px

  linkStyle 2 stroke:#dc9435,stroke-width:2px

  linkStyle 12 stroke:#dc9435,stroke-width:2px 
```