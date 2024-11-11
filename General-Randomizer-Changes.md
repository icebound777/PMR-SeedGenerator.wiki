# General Randomizer Changes

The following general gameplay changes are applied to all randomizer seeds.

## Open World

While the original Paper Mario has a very linear story progress system, the randomizer reworks this system to allow for a more open world.  
Smaller story beats are separated into their own "mini story arcs" and don't influence the rest of the game's story progress.  
Many other formerly story-progressing events are also turned into singular flags in the game's save file, and don't influence other progress at all.  
These combined allow for beating the 7 main chapters in any order.

## Homeward Shroom (key item)

All seeds start with the Homeward Shroom item in Mario's key item inventory. Pressing `A` on this item allows to warp back to the seed's starting location.  
Note that during certain story sequences the Homeward Shroom gets disabled temporarily.

## Item tossing at will

If the item menu is opened while holding the `R` button, the menu will allow Mario to throw away unwanted items.  
In the original Paper Mario, clearing out junk items was only possible by selling or storing the item at a shop, or by picking up a different item once the item inventory was full to toss a different item.

## Badge Favorites

Within the badge menu, hitting C-Right while hovering over a badge will mark or unmark that badge as favorite, shown by a little star icon next to the badge. Favorite badges are listed at the top of the badge list when the badge menu is loaded the next time.

## In-game item trackers

A new tracker sub-menu was added to the pause menu's item tab, which gives an overview over which important items Mario has found already.  
Additionally, the overworld map's different locations will show how many item checks are available there (taking the seed's settings into account), and will also show how many of these items have already been collected.

## Merlow's star piece trade and his reward system

In addition to trading 15 different items for Mario's star pieces, Merlow now offers a reward system.  
The reward system includes 6 item locations, and the respective item is awarded to Mario once he has traded certain amounts of star pieces with Merlow. These rewards are given automatically once a reward threshold is reached.  
Mario can check which items are available within this reward system by talking to Merlow.  
While Merlow's regular star piece trade items can never be items required for progression, his reward system items can.

## Berry key items

The berry items required to access different item locations in Flower Fields are special items in the randomizer.  
The first instance of each of Red Berry, Yellow Berry, Bubble Berry, and the first two instances of Blue Berry Mario collects are moved into his key item inventory instead of his consumable item inventory.  
These "key berries" can then be used to progress in Flower Fields, and do not block a slot in the consumable item inventory.

## Rip Cheato's shady deals

The Toad Town Tunnels dweller Rip Cheato originally offered 10 unique items for 64 coins each, followed by an infinite trade of 64 coins for a single Dried Shroom.  
In the randomizer the final, infinite trade is now only a single trade, after which Rip will no longer offer anything for sale.  
His pricing has also been reworked to not be such a huge money sink: He starts his first offer at 2 coins, and doubles his price every two items.  
This means buying him out will cost Mario 2, 2, 4, 4, 8, 8, 16, 16, 32, 32, 64 coins, or a total of 188 coins.

## Removed regular dark battles

In the original Paper Mario, there are some battles that take place in total darkness. Mario is required to have Watt as his active partner to illuminate these battles and to be able to hit his enemies.  
Due to the overall glitchyness of these dark battles, the "dark feature" is removed, and all dark battles and instead regular, illuminated battles.  
The only exception to this is the battle against the Big Lantern Ghost miniboss, as its special battle scripting ignores our changes to regular dark battles.

## Kent C. Koopa on Pleasant Path

Instead of having to pay Kent C. Koopa 100 coins every time Mario wants to get past him, he only requests 50 coins, and only does so once.  
After getting paid, he no longer stops Mario. He stays around on Pleasant Path, though, and can be fought later to get back the 50 coins Mario originally paid him.

## Peach's Castle warp pipe

A new blue warp pipe has been added that leads from the Castle Grounds north of Toad Town directly to the front door of Peach's Castle on top of Bowser's Castle.  
To activate this pipe connection, Mario has to hit a blue switch found next to Peach's Castle's front door.  
This makes returning to Toad Town before the final showdown, and getting to Peach's Castle again, way less of a time sink.

## Toad Town blue house lock

In the original Paper Mario, the blue house in Toad Town is locked from the inside, requiring Mario to open it from inside using the Odd Key.  
In the randomizer, the lock can instead be opened both from inside and outside of the house.

## Dry Dry Ruins mysterious block

In the original Paper Mario, this block has to be hit once, 10 times, and 100 times respectively for three item boxes to appear.  
In the randomizer, the number of hits required is reduced to once, 5 times, 10 times instead.

## Rowf's shop refresh

In the original Paper Mario, Rowf's badge shop in Toad Town would change its inventory after Mario has moved more than two rooms away and then returns.  
In the randomizer only one room transition is necessary, and alternatively Rowf can just be talked to to change the shop inventory.

## Blue push block speed up

Mario can push around the blue push blocks, required for a few puzzles in the game, way faster now.

## Item locations doubled-up

A few item locations in the original Paper Mario would give a different item the second time they're visited by Mario.  
In the randomizer, these item locations will give their two items at once on the first visit.

## Easier panel flipping

Flipping hidden panels, which usually hold star pieces, is made easier: Partners standing ontop of the panel while trying to flip it no longer prevent the flipping. Mario standing ontop of the panel, however, still blocks the panel.

## Fixes to vanilla bugs

The randomizer addresses and fixes a number of bugs present in the original Paper Mario:

* The in-battle partner menu sometimes putting the default cursor position over the wrong partner
* An in-battle move being greyed out even though Mario has enough FP to use it (caused by the Flower Saver badge)
* The Kookie Cookie item giving 30 FP instead of 15 FP when used in-battle
* The Electro Pop item giving varying amounts of FP instead of 15 FP when used in-battle
* Goombario's Multibonk move stopping way earlier than intended
* Bombette's overworld ability not properly destroying big yellow blocks
* Sushie's Tidal Wave move being able to crash the game when sucessfully hitting too many buttons of the action command
* The wrong star tile lighting up on Shooting Star Summit for freeing Klevar from Flower Fields
* Wrong location of the bomb trigger for shaking the tree in Toad Town, opening the playroom pipe
* Softlock due to Mario's partner getting stuck on collision while trying to board the train in Toad Town
* Softlock due to Bombette getting stuck on Mario during a cutscene in the Koopa Bros. Fortress's jail cell
* Whacka not dropping an item if hurt by Bombette's overworld ability
* Visiting Bow's Mansion after unlocking the chapter 3 warp pipe, but before taking said pipe, unlocking the prologue warp pipe
* Softlock due to getting caught by Tubba's Castle sentinels while Mario is using Lakilester's overworld ability
* Softlock due to interacting twice with the M. Bush enemy blocking the path to the red yoshi kid
* Crash due to Double Dipping or Triple Dipping Egg Missiles at Lava Piranha
* Sushie's Tidal Wave move being able to freeze the game during the Lava Piranha battle, phase 2
* Softlock due to missing dialogue for the Tulielip NPC in Flower Fields
* Bow's Smack and Fan Smack moves being able to crash the game when defeating Huff 'n Puff with them
* Crash by pausing and unpausing during one of the murder mystery cutscenes in Shiver City
* Chapter 7 inn keepers having the wrong NPC sprite after pausing and unpausing
* Softlock in Starborn Valley when standing between Merle and his house's door, stopping him from entering it during a cutscene
