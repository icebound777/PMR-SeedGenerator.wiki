# Seed Goal Settings

## General

You can choose which goal you want the seed to have, and how many star spirits and power stars are required to reach that goal.

## Seed Goal

* Determines how to beat the seed and get to the credits.
* Options: `Defeat Bowser`, `Open Star Way`

## Star Way - Star Spirits Required

* Determines how many star spirits are required to open up the teleporter to Star Way atop Shooting Star Summit.
* If Star Way isn't open from the start, then a signpost atop Shooting Star Summit will tell Mario what is required to open it.
* If combined with the `Star Way - Power Stars Required` setting, both the spirits and the power stars will be required.

## Require Specific Spirits

* When playing with a required number of star spirits other than 0 or 7, this setting makes it so specific spirits are needed to open Star Way.
* To know which spirits are required, the player must visit the top of Shooting Star Summit. Holograms of the required spirits will be there, indicating that they are the required ones.

## Limit Chapter Logic

* This option is an add-on to the "Require Specific Spirits" setting, which must be enabled first.
* Enabling it will render all checks in chapters where the spirit is not required out of logic.
* This means that all progression items will be placed in the required chapters. Badges and consumable items can still be found in the non-required chapters.
* Checks in the Goomba Region (Prologue), Toad Town, Toad Town Sewers and Shooting Star Summit are not considered as part of a chapter and will always be in logic.

## Star Way - Power Stars Required

* Determines how many power stars are required to open up the teleporter to Star Way atop Shooting Star Summit.
* If Star Way isn't open from the start, then a signpost atop Shooting Star Summit will tell Mario what is required to open it.
* If combined with the `Star Way - Star Spirits Required` setting, both the spirits and the power stars will be required.

## Shuffle Star Beam

* Turns the Star Beam into an item and shuffles it into the item pool. The star spirits may instead give Mario a different item when he arrives in Star Sanctuary.
* If Hallway Bowser is reached without having found the Star Beam beforehand, Bowser will give a hint on where to find the Star Beam.

## Star Beam - Star Spirits Required

* Determines how many star spirits are required to receive the Star Beam (or if Star Beam is shuffled, the item that is given instead) in Star Sanctuary.
* If the Star Beam item location isn't free, then a signpost inside of Star Sanctuary will tell Mario what is required to get the Star Beam (or other item there).
* If combined with the `Star Beam - Power Stars Required` setting, both the spirits and the power stars will be required.

## Star Beam - Power Stars Required

* Determines how many power stars are required to receive the Star Beam (or if Star Beam is shuffled, the item that is given instead) in Star Sanctuary.
* If the Star Beam item location isn't free, then a signpost inside of Star Sanctuary will tell Mario what is required to get the Star Beam (or other item there).
* If combined with the `Star Beam - Star Spirits Required` setting, both the spirits and the power stars will be required.

## Total Power Stars

* Determines how many power stars are placed in the seed.
* Cannot be lower then either of the `Star Way - Power Stars Required` or `Star Beam - Power Stars Required` settings.

## Info: Power Stars pause menu counter

* This counter is shown in the pause menu if power stars are placed in the seed, otherwise it is hidden.
* The icon in front of the "\<current> / \<max>" display shows which unlock is coming up next:
Either a Shooting Star icon for "Star Way", the Star Beam icon for "Star Beam", and if both of those are already unlocked, a Power Star icon.
* The max value in the "\<current> / \<max>" display also refers to the unlock that's coming up next.
* Example: Mario needs 10 Power Stars to open Star Way, 20 to get the Star Beam, and 35 total are placed in the seed. Then the Power Star counter will show:
  * "[Shooting Star icon] \<current> / 10", if Mario has fewer than 10 Power Stars,
  * "[Star Beam icon] \<current> / 20", if Mario has 10 or more, but fewer than 20 Power Stars,
  * "[Power Star icon] \<current> / 35", if Mario has 20 or more Power Stars.
