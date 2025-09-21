# Getting Started with JavaScript and KubeJS
## The Basics
<sup>(Minecraft 1.20.1 with KubeJS)</sup>  

By the end of this section, you should:

 - Understand what JavaScript is and how it’s used in KubeJS.

 - Write your first KubeJS script.

 - Learn the basics of modifying Minecraft through code.
> [!Important]
> While it is possible to write scripts using a text editor like the generic note pad on Windows, it's highly recommended to use a code editor(Visual Studio Code, etc) as it's easier to find errors in your js files when using them.

**1. What is KubeJS?**

KubeJS is a Minecraft mod that uses JavaScript to change how the game works.  
It gives you events like:

 - When recipes load

 - When a player logs in

 - When the server starts

Inside these events, you can write code to add recipes, change drops, send messages, and more.  
Think of it like telling Minecraft:  
_"Hey, when the game loads, change recipes, drops, or add behavior automatically!"_

**2. Script Folders**

When you install KubeJS, depending on if you've installed it through an application like curseforge to a modpack, or directly to your minecraft instance, it creates a folder in your Minecraft/Instance directory:
```markdown
kubejs/
├── startup_scripts/   ← runs once when Minecraft boots
├── server_scripts/    ← runs when a world/server loads
└── client_scripts/    ← runs on the client side only
```
`startup_scripts/`
 - Runs before worlds exist.
 - Good for: registering new items, blocks, or fluids.
 - Not good for: player events, recipes, loot.

`server_scripts/`
 - Runs when the server/world loads.
 - Good for: recipes, loot tables, tags, player events.
 - This is where most gameplay scripting happens.

`client_scripts/`
 - Runs on the client only.
 - Good for: JEI tweaks, hiding items, client visuals.

**3. Server Script Example (Recipes)**

Let’s make a file inside:
```js
kubejs/starter_scripts/hello.js
```
Write this code:
```js
// hello.js
console.info('Hello from KubeJS!')

// This runs when recipes are loaded
ServerEvents.recipes(event => {
  console.info('Loading custom recipes...')

  // Example: Shapeless crafting recipe
  event.shapeless('minecraft:diamond', [
    'minecraft:dirt',
    'minecraft:stick'
  ])
})
```

Breakdown:  
 - `console.info('Hello from KubeJS!')` → Prints to the log so you know the script is running.
 - `ServerEvents.recipes(event => { ... })` → Tells KubeJS: “Run this code when recipes are loading.”
 - `event.shapeless(...)` → Adds a shapeless recipe (no crafting pattern needed).
 - `'minecraft:diamond'` → Output item.
 - `['minecraft:dirt', 'minecraft:stick']` → Ingredients list.  

Now you can craft 1 diamond from 1 dirt + 1 stick.

**4. Server Script Example (Player Events)**  
Let’s make a file inside:
```js
kubejs/server_scripts/player_events.js
```
Write this code:
```js
console.info('Loaded Player Events')

PlayerEvents.loggedIn(event => {
  // Runs when a player logs into the world
  event.player.tell('Welcome to the server!')

  // Example: give starter kit on first join
  if (!event.player.stages.has('new_join')) {
    event.player.stages.add('new_join')
    event.player.give('minecraft:stone_pickaxe')
  }
})
```
Breakdown:
 - `console.info('Loaded Player Events')` → Confirms the file was loaded.
 - `PlayerEvents.loggedIn(...)` → Triggered whenever a player joins.
 - `event.player.tell('...')` → Sends a private chat message to that player.
 - `if (!event.player.stages.has('new_join')) { ... }`
     - Checks if the player has the stage `new_join`.
     - If not, it means this is their first join.
 - `event.player.stages.add('new_join')` → Marks that they’ve joined before.
 - `event.player.give('minecraft:stone_pickaxe')` → Gives them a starter pickaxe.

This ensures players only get the starter kit once.

**5. Startup Script Example (Custom Item)**  
Let’s make a file inside:
```js
kubejs/startup_scripts/items.js
```
Write this code:
```js
StartupEvents.registry('item', event => {
  event.create('magic_stick')
    .displayName('Magic Stick')
    .tooltip('A stick filled with mysterious power')
})
```
Breakdown:
 - `StartupEvents.registry('item', event => { ... })` → Runs when Minecraft is registering items.
 - `event.create('magic_stick')` → Creates a new item with ID kubejs:magic_stick.
 - `.displayName('Magic Stick')` → Sets the item’s name in-game.
 - `.tooltip('...')` → Adds extra text when you hover over the item.

Now you have a new custom item called Magic Stick.

**6. Client Script Example (JEI Tweaks)**  
Let’s make a file inside:
```js
kubejs/client_scripts/jei.js
```
Write this code:
```js
JEIEvents.hideItems(event => {
  event.hide('minecraft:stone_pickaxe') // hides from JEI
})
```
Breakdown:
 - `JEIEvents.hideItems(...)` → Runs when JEI loads its item list.
 - `event.hide('minecraft:stone_pickaxe')` → Hides the stone pickaxe so it won’t show in JEI.

This is client-side only and won’t affect recipes or gameplay.

**7. Quick JavaScript Basics**  
Here are some simple JavaScript things you’ll use a lot:

 - Variables
```js
let item = 'minecraft:stone'
console.info(item) // prints "minecraft:stone"
```
 - Arrays (lists of things)
```js
let ingredients = ['minecraft:stick', 'minecraft:string']
event.shapeless('minecraft:lead', ingredients)
```
 - Functions
```js
function greet(name) {
  console.info('Hello, ' + name)
}
greet('Steve') // prints "Hello, Steve"
```
 - If Statements
```js
let hasMod = Platform.isLoaded('farmersdelight')
if (hasMod) {
  console.info('Farmers Delight is installed!')
}
```
**Practice Ideas**  
Try making these scripts on your own:

 1. Add a recipe that turns sand into glass without smelting.
 2. In `player_events.js`, send a message when a player dies using `PlayerEvents.death`.
 3. In `startup_scripts/`, create your own funny custom tool item.
 4. In `client_scripts/`, hide an item you don’t like seeing in JEI.
> [!Tip] 
> Don’t worry if you don’t understand all JavaScript right away — start small.  
> Use console.info(...) a lot to see what’s happening.  
> Look at other KubeJS scripts for inspiration.  
> Always restart your game after editing scripts (reload doesn’t work for everything).  
## Loot Tables, Tags & JavaScript Fundamentals
<sup>(Minecraft 1.20.1 with KubeJS/Lootjs addon)<sup/>  
By the end of this section, you should:
 - Understand what loot tables and tags are in Minecraft.
 - Use KubeJS to change drops and define tags.
 - Learn more JavaScript concepts (loops, objects, functions).

**1. What Are Loot Tables?**  
 - Loot tables decide what items drop when you break blocks, kill mobs, or open chests.
 - Example: grass usually drops seeds, zombies drop rotten flesh.
 - With KubeJS, you can add, remove, or modify drops.

**2. Loot Table Example (Grass Drops Straw)**  
<sup>(This example uses an item from Farmer's Delight)<sup/>  

Let’s make a file inside:
```js
kubejs/server_scripts/loot.js
```
Write this code:
```js
// Example: Add custom straw drop when breaking grass
LootJS.modifiers(event => {
  // Adds a new drop to grass
  event.addBlockLootModifier('minecraft:grass')
    .addLoot('farmersdelight:straw')
})
```
Breakdown:
 - `LootJS.modifiers(event => { ... })` → Lets you edit or add loot.
 - `event.addBlockLootModifier('minecraft:grass')` → Targets the grass block’s loot table.
 - `.addLoot('farmersdelight:straw')` → Adds straw as a possible drop.

Now, breaking grass can drop straw.

**3. Loot Example with Conditions**  
Lets write this code in our previous `loot.js` file:
```js
  // Example: Zombie has a 50% chance to drop an emeraldLootJS.modifiers(event => {
  event.addEntityLootModifier('minecraft:zombie')
    .randomChance(0.5)
    .addLoot('minecraft:emerald')
```
It should look like this:
```js
// Example: Add custom straw drop when breaking grass
LootJS.modifiers(event => {
  // Adds a new drop to grass
  event.addBlockLootModifier('minecraft:grass')
    .addLoot('farmersdelight:straw')
  // Example: Zombie has a 50% chance to drop an emerald
  event.addEntityLootModifier('minecraft:zombie')
    .randomChance(0.5)
    .addLoot('minecraft:emerald')
})
```
Breakdown:
 - added new lines to previous script for another loot table
 - `addEntityLootModifier('minecraft:zombie')` → Targets zombies.
 - `.randomChance(0.5)` → 50% chance.
 - `.addLoot('minecraft:emerald')` → Drops an emerald when successful.

**4. What Are Tags?**
 - Tags are groups of items/blocks.
 - Example: `#forge:ingots/iron` → any mod’s iron ingot counts as “iron ingot”.
 - Used in recipes, tools, and mechanics so mods don’t have to hardcode single items.

**5. Tag Example (Ropes)**  
<sup>(This example uses items from Farmer's Delight and Beautify)<sup/>

Let’s make a file inside:
```js
kubejs/server_scripts/tags.js
```
Write this code:
```js
console.info('Loaded Item Tags')

ServerEvents.tags('item', event => {
  // Create a "ropes" tag
  let ropes = ['minecraft:lead']

  if (Platform.isLoaded('farmersdelight')) ropes.push('farmersdelight:rope')
  if (Platform.isLoaded('beautify')) ropes.push('beautify:rope')

  event.add('forge:ropes', ropes)
})
```
Breakdown:
 - `ServerEvents.tags('item', event => { ... })` → Runs when item tags load.
 - `let ropes = ['minecraft:lead']` → Start with vanilla lead.
 - `if (Platform.isLoaded(...))` → Only add items if the mod is installed.
 - `event.add('forge:ropes', ropes)` → Defines a new tag called `forge:ropes`.

Now any recipe using `#forge:ropes` will accept lead, Farmers Delight rope, or Beautify rope.

**6. JavaScript Fundamentals (Expanded)**  
 - Objects (key-value pairs)  
<sup>Objects are like containers for data.</sup>  
```js
let chances = {
  wood: 0.5,
  stone: 0.3,
  diamond: 0.1
}

console.info(chances.wood) // 0.5
```
<sup>In KubeJS, objects often help organize settings.</sup>  

 - Loops (repeat actions)  
<sup>Loops let you repeat code for multiple items.</sup>  
```js
let ores = ['minecraft:iron_ore', 'minecraft:gold_ore']

LootJS.modifiers(event => {
  for (let ore of ores) {
    event.addBlockLootModifier(ore).addLoot('minecraft:diamond')
  }
})
```
<sup>Now both iron ore and gold ore drop a diamond too.</sup>  

 - Functions (reusable code)  
<sup>Functions let you define behavior once and reuse it.</sup>
```js
function addRareDrop(entity, item) {
  LootJS.modifiers(event => {
    event.addEntityLootModifier(entity)
      .randomChance(0.1)
      .addLoot(item)
  })
}

addRareDrop('minecraft:skeleton', 'minecraft:bow')
addRareDrop('minecraft:creeper', 'minecraft:music_disc_13')
```
<sup>This saves typing when you want multiple mobs to have rare drops.</sup>  

**Practice Ideas**  
 1. Make zombies drop bread 25% of the time.
 2. Create a tag `#forge:gemstones` that includes diamond, emerald, and amethyst.
 3. Use a loop to add gunpowder drops to creeper, ghast, and witch.
 4. Write a function that takes a block and item, then makes that block drop the item with 100% chance.

## Mastering Recipes
<sup>(Minecraft 1.20.1 with KubeJS)</sup>  

By the end of this section, you should:
 - Understand the difference between shaped and shapeless recipes.
 - Use tags inside recipes.
 - Add conditional recipes based on mods or other factors.
 - Apply JavaScript concepts to make recipes cleaner and reusable.  

 **1. Shapeless Recipes**  
 - Shapeless recipes don’t require a pattern; ingredients can be placed in any order.  
 - Example: crafting leads from string + slimeball.

Lets make a file inside:
```js
kubejs/server_scripts/recipes.js
```
Write this code:
```js
ServerEvents.recipes(event => {
  // Give slimeball + string = lead
  event.shapeless('minecraft:lead', [
    'minecraft:string',
    'minecraft:slime_ball'
  ])
})
```
Breakdown:
 - `ServerEvents.recipes(event => { ... })` → Runs when recipes are loading.
 - `event.shapeless(output, ingredients)` → Defines a shapeless recipe.
   - `output` = item crafted
   - `ingredients` = array of item IDs
 - Ingredients can be tags instead of individual items.
 ```js
 event.shapeless('minecraft:lead', ['#forge:string', 'minecraft:slime_ball'])
```
Now any item in `#forge:string` can be used.

**2. Shaped Recipes**
 - Shaped recipes require a pattern (like vanilla crafting).
 - Example: crafting a custom magic wand.  
 Lets make a file inside:
 ```js
 ServerEvents.recipes(event => {
  event.shaped('kubejs:magic_stick', [
    '  S',
    ' W ',
    'S  '
  ], {
    S: 'minecraft:stick',
    W: '#forge:ingots/iron'
  })
})
```
Breakdown:
 - First argument = output.
 - Second argument = pattern, each string is a row in the crafting table.
 - Third argument = mapping letters in pattern to items/tags.
   - `S` → stick
   - `W` → any iron ingot (tag).
 - Spaces = empty slots.  

This allows complex recipes with specific positioning.

**3. Conditional Recipes**  
 - Sometimes you want a recipe only if a mod is installed.
 ```js
ServerEvents.recipes(event => {
  if (Platform.isLoaded('farmersdelight')) {
    event.shapeless('farmersdelight:straw', ['minecraft:wheat'])
  }
})
```
 - `Platform.isLoaded('modid')` → Checks if the mod exists.
 - Great for cross-mod compatibility.

 **4. Using Tags in Recipes**  
 - Tags make recipes flexible.
 - Example: any item tagged #forge:ingots/iron can be used.
```js
event.shapeless('kubejs:iron_nugget_bag', ['#forge:ingots/iron', 'minecraft:string'])
```
Now this recipe works with iron from any mod that’s tagged.  

**Advanced Recipe JavaScript**  
Loops for Multiple Recipes
```js
let seeds = ['minecraft:wheat_seeds', 'minecraft:melon_seeds', 'minecraft:pumpkin_seeds']

ServerEvents.recipes(event => {
  for (let seed of seeds) {
    event.shapeless('minecraft:bread', [seed, 'minecraft:wheat'])
  }
})
```
 - Loops reduce repetitive code for multiple similar recipes.  
<sup>(This is just an example. Depending on what you're doing, it may be easier to just use tags to achieve the same outcome.)</sup>

Functions for Reusable Recipes
```js
function makeMagicWand(output, ingotTag) {
  ServerEvents.recipes(event => {
    event.shaped(output, [
      '  S',
      ' W ',
      'S  '
    ], {
      S: 'minecraft:stick',
      W: ingotTag
    })
  })
}

makeMagicWand('kubejs:magic_stick', '#forge:ingots/iron')
makeMagicWand('kubejs:golden_magic_stick', '#forge:ingots/gold')
```
This lets you create multiple variants without copying code.  
<sup>(This is just an example. Depending on what you're doing, it may be easier to just use tags to achieve the same outcome.)</sup>  

Objects for Ingredient Sets
```js
let recipeMap = {
  'kubejs:lead': ['minecraft:string', 'minecraft:slime_ball'],
  'kubejs:rope': ['#forge:string', 'farmersdelight:straw']
}

ServerEvents.recipes(event => {
  for (let output in recipeMap) {
    event.shapeless(output, recipeMap[output])
  }
})
```
 - Objects are great for mapping outputs to ingredients.
 - Easier to maintain and expand later.

 **Practice Ideas**
 1. Make a shapeless recipe for emerald + gold nugget = lucky coin.
 2. Make a shaped recipe for diamond armor using custom patterns.
 3. Use tags to make a recipe that works with any mod’s ingots.
 4. Write a function to generate multiple colored magic wands with different ingots.
 5. Create a recipe that only exists if a specific mod is installed.
## Player Events
<sup>(Minecraft 1.20.1 with KubeJS)</sup>

By the end of this section, you should:
 - Understand key player events (login, death, respawn, inventory changes).
 - Use stages to track player progress or states.
 - Combine player events with recipes, loot, and tags for advanced gameplay.
 - Expand JavaScript knowledge with conditional logic and event handling.

 **1. Player Login Event**  
Let’s make a file inside:
```js
kubejs/server_scripts/player_events.js
```
Write this code:
```js
PlayerEvents.loggedIn(event => {
  // Welcome message
  event.player.tell('Welcome to the server!')

  // Starter kit on first join
  if (!event.player.stages.has('new_join')) {
    event.player.stages.add('new_join')
    event.player.give('minecraft:stone_pickaxe')
    event.player.tell('You received a starter pickaxe!')
  }
})
```
Breakdown:
 - `PlayerEvents.loggedIn(event => { ... })` → Triggered whenever a player joins.
 - `event.player.tell('...')` → Sends a private chat message.
 - `event.player.stages.has('new_join')` → Checks if the player has already joined before.
 - `event.player.stages.add('new_join')` → Adds a stage to mark the player as “joined.”
 - `event.player.give('minecraft:stone_pickaxe')` → Gives a starter item.

> [!Tip]  
> Stages are perfect for tracking progression, unlocking items, or limiting rewards to one-time events.

**2. Player Death Event**  
Lets add this to `player_events.js`:
```js
PlayerEvents.death(event => {
  const player = event.player
  player.tell('You died! Be careful next time.')

  // Example: Drop extra item on death
  player.world.spawnItem(player.position, 'minecraft:rotten_flesh', 1)
})
```
It should look like this:
```js
PlayerEvents.loggedIn(event => {
  // Welcome message
  event.player.tell('Welcome to the server!')

  // Starter kit on first join
  if (!event.player.stages.has('new_join')) {
    event.player.stages.add('new_join')
    event.player.give('minecraft:stone_pickaxe')
    event.player.tell('You received a starter pickaxe!')
  }
})

PlayerEvents.death(event => {
  const player = event.player
  player.tell('You died! Be careful next time.')

  // Example: Drop extra item on death
  player.world.spawnItem(player.position, 'minecraft:rotten_flesh', 1)
})
```
Breakdown:
 - When seperated you can have multiple events in one script.
 - `PlayerEvents.death(event => { ... })` → Triggered when a player dies.
 - `player.world.spawnItem(position, itemID, count)` → Spawns items at the player’s location.
 - You can use this to add custom death penalties or rewards.

**3. Player Respawn Event**  
Lets add this to `player_events.js`:
```js
PlayerEvents.respawn(event => {
  const player = event.player
  player.tell('Welcome back! Watch your health.')
})
```
Breakdown:
 - Triggered immediately after a player respawns.
 - Useful for sending reminders, restoring items, or applying effects.

**4. Inventory Change Event**  
Lets add this to `player_events.js`:
```js
PlayerEvents.inventoryChanged(event => {
  const player = event.player

  // Check if player picked up a diamond
  if (player.inventory.contains('minecraft:diamond')) {
    player.tell('You found a diamond!')
  }
})
```
Breakdown:
 - `PlayerEvents.inventoryChanged(event => { ... })` → Runs whenever the inventory updates.
 - Can be used for tracking collectibles, triggering quests, or achievements.

 **5. Combining Player Events with Recipes & Loot**
  - Example: Give a special item after crafting a custom recipe  

 Lets add this to `player_events.js`:
```js
PlayerEvents.inventoryChanged(event => {
  const player = event.player

  if (player.inventory.contains('kubejs:magic_stick')) {
    player.tell('You crafted the Magic Stick!')
  }
})
```
 - You can combine this with shaped/shapeless recipes to trigger messages, unlock new stages, or start quests.

 **6. Conditional Logic & Loops for Player Events**  
 - Loops and conditions help handle multiple events efficiently.

Lets change the script from **1** to this:
```js
const starterItems = ['minecraft:stone_pickaxe', 'minecraft:bread', 'minecraft:torch']

PlayerEvents.loggedIn(event => {
  const player = event.player
  if (!player.stages.has('new_join')) {
    player.stages.add('new_join')
    for (let item of starterItems) {
      player.give(item)
    }
    player.tell('Your starter kit has been delivered!')
  }
})
```
Breakdown:
 - `for (let item of starterItems)` → Gives all items in the array.
 - Makes it easy to scale up starter kits or rewards.

**Practice Ideas**  
 1. Death penalty: Drop one extra item from the player’s inventory on death.
 2. Welcome quest: Give a temporary quest item to players on first join.
 3. Respawn reminder: Check if a player lost a special item and restore it on respawn.
 4. Inventory tracker: Announce in chat when players collect rare items like diamonds or emeralds.
 5. Stage-based rewards: Unlock advanced tools only after the player crafts certain items.
 
## Building a Mini-Mod System with KubeJS
<sup>(Minecraft 1.20.1 with KubeJS/LootJS addon)</sup> 
 
You can't really build a mod with KubeJS but sometimes it can feel like it's exactly what you're doing.  
By the end of this section, you should:
 - Combine recipes, loot tables, tags, and player events.
 - Create a small, playable “mod system” with progression.
 - Use JavaScript best practices to make your scripts clean and reusable.

 **1. Setup Folder Structure**  
```markdown
kubejs/
├── server_scripts/
│   ├── loot.js
│   ├── recipes.js
│   ├── tags.js
│   └── player_events.js
├── startup_scripts/
│   └── items.js
└── client_scripts/
    └── jei.js
```
Keep each system in its own file for modular and maintainable scripts.

**2. Custom Starter Item (Startup Script)**  
File: `startup_scripts/items.js`
```js
StartupEvents.registry('item', event => {
  event.create('magic_stick')
    .displayName('Magic Stick')
    .tooltip('A stick infused with mystical power')
})
```
 - Registers a new item `kubejs:magic_stick`.
 - Can now be used in recipes or given to players.

 **3. Custom Tag (Server Script)**  
 File: `server_scripts/tags.js`
 ```js
 ServerEvents.tags('item', event => {
  let magicMaterials = ['minecraft:diamond', 'minecraft:gold_ingot']

  if (Platform.isLoaded('farmersdelight')) {
    magicMaterials.push('farmersdelight:magic_essence')
  }

  event.add('kubejs:magic_materials', magicMaterials)
})
```
 - Creates a tag `#kubejs:magic_materials`.
 - Flexible: recipes can now accept any of these items.

 **4. Recipes Using Tags & Conditions**  
File: `server_scripts/recipes.js`
```js
ServerEvents.recipes(event => {
  // Shapeless recipe for magic stick using any magic material
  event.shapeless('kubejs:magic_stick', ['kubejs:magic_materials', 'minecraft:stick'])

  // Conditional recipe: only if Farmers Delight is loaded
  if (Platform.isLoaded('farmersdelight')) {
    event.shapeless('farmersdelight:straw_block', ['farmersdelight:straw', 'minecraft:string'])
  }
})
```
This demonstrates:
 - Shapeless recipes
 - Tags as ingredients
 - Conditional recipes

 **5. Custom Loot Table (Server Script)**  
File: `server_scripts/loot.js`
```js
LootJS.modifiers(event => {
  // Grass now has a chance to drop magic stick
  event.addBlockLootModifier('minecraft:grass')
    .randomChance(0.05)
    .addLoot('kubejs:magic_stick')

  // Zombie drops a random magic material
  event.addEntityLootModifier('minecraft:zombie')
    .randomChance(0.2)
    .addLoot('kubejs:magic_materials')
})
```
 - Adds a 5% chance for grass to drop a magic stick.
 - Zombies have a 20% chance to drop a magic material.

**6. Player Events & Progression**  
File: `server_scripts/player_events.js`
```js
const starterKit = ['minecraft:stone_pickaxe', 'minecraft:bread', 'minecraft:torch']

PlayerEvents.loggedIn(event => {
  const player = event.player
  // Starter kit only on first join
  if (!player.stages.has('new_join')) {
    player.stages.add('new_join')
    for (let item of starterKit) {
      player.give(item)
    }
    player.tell('Your starter kit has been delivered!')
  }

  // Reward player for crafting magic stick
  if (player.inventory.contains('kubejs:magic_stick') && !player.stages.has('crafted_magic_stick')) {
    player.stages.add('crafted_magic_stick')
    player.tell('Congratulations! You crafted the Magic Stick!')
  }
})
```
Breakdown:
 - Gives starter kit on first join.
 - Tracks player crafting achievements with stages.
 - Uses loops and conditions for clean, reusable logic.

**7. Client Script Example (Optional JEI Tweaks)**  
File: `client_scripts/jei.js`
```js
JEIEvents.hideItems(event => {
  event.hide('minecraft:stone_pickaxe') // hides basic pickaxe from JEI
})
```
Makes the player focus on new custom items.

**8. JavaScript Best Practices in KubeJS**  
 - Use arrays and loops to handle multiple items or recipes.
 - Use functions for repeated logic (like creating similar recipes or loot drops).
 - Use stages for tracking player progress and achievements.
 - Use Platform.isLoaded to make scripts compatible with other mods.

**Practice Ideas**
 1. Add a new rare drop for a mob only after a player crafts the magic stick.
 2. Create a multi-step quest: collect materials → craft magic stick → receive reward.
 3. Make a tag-based recipe where any gem can be used to craft a custom item.
 4. Add loot table modifiers for chests in dungeons to include your custom items.
 5. Experiment with conditional events: only give rewards if a certain mod is installed.

## Visual Aid
Included here is a flowchart to help you visualize everything.
```mermaid
flowchart LR
    %% Startup Scripts
    subgraph Startup["startup_scripts/"]
        style Startup fill:#4363B1,stroke:#000,stroke-width:1px
        A["Register Custom Items<br>event.create()"]
        A --> |"Creates new IDs"| Recipes
        A --> |"Creates loot items"| Loot
        A --> |"Defines player items"| PlayerEvents
    end

    %% Server Scripts
    subgraph Server["server_scripts/"]
        style Server fill:#3CB371,stroke:#000,stroke-width:1px
        Recipes["Recipes<br>ServerEvents.recipes"]
        Recipes --> |"Uses tags & ingredients"| Tags
        Recipes --> |"Triggers player progress"| PlayerEvents
        Tags["Tags<br>ServerEvents.tags"] --> |"Ingredient mapping"| Recipes
        Loot["Loot Tables<br>LootJS.modifiers"] --> |"Drops items for player"| PlayerEvents
        Loot --> |"Influences crafting"| Recipes
        PlayerEvents["Player Events<br>loggedIn, death, respawn, inventoryChanged"] --> |"Tracks stages & gives items"| dummyS[ ]
        dummyS --> ServerMain[Server]
    end

    %% Client Scripts
    subgraph Client["client_scripts/"]
        style Client fill:#DAA520,stroke:#000,stroke-width:1px
        JEI["JEI Tweaks<br>JEIEvents.hideItems"] --> |"Affects UI / visibility"| Player
    end

    %% Player
    Player[(Player)] --> |"Interacts with server scripts"| dummyS
    Player --> |"Collects items & loot"| Loot

    %% Progression Flow with spacing
    Player --> Stage1["Stage:<br>new_join"]
    Stage1 --> |"Gives starter kit"| Player
    Player --> Stage2["Stage:<br>crafted_magic_stick"]
    Stage2 --> |"Unlocks rewards"| Player
    Player --> Stage3["Stage:<br>defeated_zombie"]
    Stage3 --> |"Receives loot"| Player
    Player --> Stage4["Stage:<br>collected_diamond"]
    Stage4 --> |"Triggers achievement"| Player

    %% Node Styles (Progression)
    style Stage1 fill:#FF3366,stroke:#000,stroke-width:1px
    style Stage2 fill:#FF3366,stroke:#000,stroke-width:1px
    style Stage3 fill:#FF3366,stroke:#000,stroke-width:1px
    style Stage4 fill:#FF3366,stroke:#000,stroke-width:1px

    %% Link Styles
    %% Startup -> Server
    linkStyle 0 stroke:#1E50A0,stroke-width:2px
    linkStyle 1 stroke:#1E50A0,stroke-width:2px
    linkStyle 2 stroke:#1E50A0,stroke-width:2px
    %% Server interactions
    linkStyle 3 stroke:#228B22,stroke-width:2px
    linkStyle 4 stroke:#228B22,stroke-width:2px
    linkStyle 5 stroke:#228B22,stroke-width:2px
    linkStyle 6 stroke:#228B22,stroke-width:2px
    linkStyle 7 stroke:#228B22,stroke-width:2px
    %% Server -> Player via dummy
    linkStyle 8 stroke:#DAA520,stroke-width:2px
    %% Player progression links
    linkStyle 9 stroke:#FF1493,stroke-width:2px
    linkStyle 10 stroke:#FF1493,stroke-width:2px
    linkStyle 11 stroke:#FF1493,stroke-width:2px
    linkStyle 12 stroke:#FF1493,stroke-width:2px
    linkStyle 13 stroke:#FF1493,stroke-width:2px
    linkStyle 14 stroke:#FF1493,stroke-width:2px
    linkStyle 15 stroke:#FF1493,stroke-width:2px
    linkStyle 16 stroke:#FF1493,stroke-width:2px
    %% Client -> Player
    linkStyle 17 stroke:#DAA520,stroke-width:2px
```