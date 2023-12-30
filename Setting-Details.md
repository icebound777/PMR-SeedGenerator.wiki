## Randomizer Settings
### Shuffle Items
* Includes freestanding items on the overworld.
* Include items, badges and key items located in ? blocks.
* Includes items found in trees and bushes.
* Includes rewards handed over / traded by NPCs.

### Shopsanity
* Items sold by regular shops can be bought infinitely if they are consumables. Badges and key items can only be bought once. Rowf's items all count as unique.
* Rowf's badge shop now sells random items, and he upgrades his inventory after each star spirit saved. He starts out with 4 available items, and adds 3 new ones for every star spirit saved until 4 total spirits are saved.
* Merlow's badge shop has random items for sale. These will never be items required for progression.
* Merlow's reward program (custom made for the randomizer) can however hold progression items.

### Shuffle Coins
* When generating seeds combining coinsanity options and settings that add new items to the item pool (Power stars, item pouches), coins will now be prioritized as objects to replace from the item pool.
* When adding the new item, coins will be replaced first until there are only 20 coins or less left in the item pool.

### Include Hidden Panels
* The Ultra Hammer or Super Boots are required to flip panels.
* Logic doesn't consider it required to have the I Spy badge to detect panels, so it is highly recommended to use the Always I Spy setting if the player is not familiar with the locations.

### Keysanity
* Items affected by this setting: Fortress Key, Ruins Key, Pyramid Stone, Lunar Stone, Diamond Stone, Castle Key (Tubba's Castle), Toy Train, Dictionary, Mystery Note, Magical Bean, Fertile Soil, Miracle Water, Bubble Berry, Red Berry, Blue Berry, Yellow Berry, Crystal Berry, Water Stone, Blue Key, Red Key, Palace Key, Castle Key (Bowser's Castle).

### Koopa Koot Favors
* Koot will have new favors after every completed chapter. The order of the favors follows the original game, no matter the order chapters are completed.
* Coin rewards are only shuffled if "Shuffle Favor Coins" is also active.
* Quest items obtained or handed out as part of Koot's favors cannot be done before the related favor is started.

### Gear Shuffle
* If Mario has an insufficient hammer after opening the chest in the ruins or volcano, the block obstacle will automatically break.
* If Mario has insufficient boots after opening the chest in the mansion, the boarded floor will automatically break and it will be possible to hit the big blue switch with a regular jump.
* Vanilla Mode: Hammer blocks in dungeons are progressive. The blocks will always be a tier above your hammer as you enter the dungeon, so you can break them by getting the dungeon hammer.
* Gear Location Shuffle Mode: To allow a wider variety of playthroughs, this option removes the stone and metal blocks that usually prevent access to the Ultra Boots room in the sewers.

### Cosmetics
Random Pick means the color is determined during seed generation and will stay consistent throughout gameplay.
Random On Every Load means the color will be picked at random ingame, and might change frequently.
Random Pick includes the default color palette, so it is possible to see no change if said default is randomly picked.
Random Pick (No Vanilla) does not include the default color palette and picks a random color among the rest.
Color options for more partners will be added in the future.

## Difficulty Settings
### Enemy Difficulty
* Progressive Scaling gets harder according to the number of progression key items and partners Mario acquires.
* Partners give 3x more progress score than key items.
* If the number of chapters beaten is greater than the current difficulty level determined by the progress score, then the amount of chapters completed dictates the difficulty instead. For example, if Mario has saved 3 star spirits, but he has a low progress score which would only compute as chapter 3 difficulty, chapter 4 difficulty is used.
* When playing with "Shuffle Chapter Difficulties" and starting from a location other than Toad Town, the maximum difficulty for the starting chapter will be 3.
* The following battles are unaffected by this setting and will have vanilla stats: All enemies/bosses in Toad Town Tunnels, all enemies/bosses in chapter 8, Dojo Fights (Toad Town), Kent C. Koopa (Pleasant Path), Anti Guy (Toy Box).

### Item Traps
* Item traps cannot be in shops. Anywhere else is fair play.
* The Ultra Stone and partner upgrades are more likely to appear as traps.

### Star Spirits Required
* Determines how many star spirits are required to complete the game.
* The current number of star spirits left to save can be observed at Shooting Star Summit, by counting the unlit stars on the ground at the top.

### Require Specific Spirits
* When playing with a required number of star spirits other than 0 or 7, this setting makes it so specific spirits are needed.
* To know which spirits are required, the player must visit the top of Shooting Star Summit. Holograms of the required spirits will be there, indicating that they are the required ones.

### Limit Chapter Logic
* This option is an add-on to the "Require Specific Spirits" setting, which must be enabled first.
* Enabling it will render all checks in chapters where the spirit is not required out of logic.
* This means that all progression items will be placed in the required chapters. Badges and consumable items can still be found in the non-required chapters.
* Checks in the Goomba Region (Prologue), Toad Town, Toad Town Sewers and Shooting Star Summit are not considered as part of a chapter and will always be in logic.

### Badge Synergy
* Increases Mario's strength the more badges of similar type he wears.
* For every 3 jump-related badges that are equipped, Mario's jump attacks deal one more damage (up to +3).
* For every 3 hammer-related badges that are equipped, Mario's hammer attacks deal one more damage (up to +3).
* For multi-hit attacks this bonus is only applied to the first hit.
* The attack bonus does not apply to attacks that hit more than one enemy at the exact same time, like the Quake badges.
* The current potency of the bonuses can be viewed on the Badges tab of the pause menu.

### Add Unused Badge Duplicates
* Adds copies of the following badges to the item pool: Happy Heart, Happy Flower, Flower Saver, Damage Dodge, Power Plus, Defend Plus (2), HP Plus (2), FP Plus(2).

### Add Beta Items
* Adds the following badges to the item pool: Mini Hammer Chg, Mini Jump Chg, Berserker, Right On, Auto Jump, Auto Smash, Crazy Heart, Mega HP Drain, Autobounce, Flower Fanatic, Super Jump, Super Smash, Super Focus, Shrink Smash, Quake Bounce, Attack FX F, Healthy Healthy.
* Adds the following items to the item pool: Insecticide Herb, Hustle Drink.
* The costs and effects of some beta badges have been slightly rebalanced.
* Berserker has been modified to prevent softlocks. When equipped, partners will be able to run away, and Mario will automatically use Star Beam against Bowser when he shields.
* When combined with the Badge Synergy option, the new hammer and jump badges will add attack power just like the regular ones.

### Progressive Badges
* Removes all jump charge, hammer charge, quake hammer badges, as well as Power Jump / Mega Jump and Power Smash / Mega Smash from the item pool. Then, 3 progressive badges are added for each of those 5 badge families. Beta badges are inserted into the progressive sequence, even if beta badges are turned off.

### Badge Pool Limit
* Sets the maximum amount of badges that can be in the item pool.
* The seed generator will collect all badges available according to chosen settings, then remove badges at random until the badge pool limit is reached.
* For reference, the vanilla item pool has 79 badges.

### Hammerless Start
* When playing with Hammerless start, the bush in Jr. Troopa's playground is considered a big chest and contains an upgrade as well.
* Bombette can be used to bomb most trees, ground blocks, the whale and the frozen pond in Shiver City.

### Jumpless Start
* Enabling it will make Mario start without any boots. The first set of boots will be found in a random item location.
* Until Mario finds boots, he will be unable to jump, both in battles and on the overworld.
* Some unintuitive actions might be required, like using Parakarry to climb stairs/ledges or using Kooper to gain height and hit floating blocks.
* As a Quality of Life, Mario can still activate Save Blocks and Heart Blocks by standing below them and pressing A.
