---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

title: Epsilon Emerald
layout: default
---

# Changelog

This document serves to record changes made between releases, newest version first.

## v1.0.7

- Reworked remaining trainer parties, including bosses
- Gave Iron Head & Psychic Fangs to Metang & Metagross
- Placed Beedrillite, Pidgeotite Kangaskhanite, Mewtonite X Mewtwonite Y, Scizorite
- Made other Mega Stones available at the Frontier Exchange
- Mr. Rime, etc, no longer required for National Dex completion
- Use the clean floor layout for Sky Pillar before Delta Episode cleared
- Added the Unknown Dungeon, accessible by Soaring with Mew in the party
- Added the Scheduling O-Power, to make Berries grow and more
- Old Guys now give information about how many are left to hand out O-Powers
- Adjusted # of Masuda method shiny rolls from 5 to 2
- Updated region map and soaring map
- Optimized Soaring graphics
- Battling Secret Base Pals or owners now requires Bronze Rank
- Speaking to Lisia while at the final checkpoint in the Miloticite quest now forces her and Wallace's participation in the next Master rank Contest
- Set the remaining Hoenn starter as 'seen' by speaking to the bag in Birch's lab
- Made the Frontier's Lvl 50 mode open to all
- Added new in-game trades: Slakoth -> Makuhita, Pikachu -> Pinsir, Bellossom -> Galarian Corsola, Shuckle -> Miltank
- In-gamde trades are now guaranteed at least one perfect IV, as in ORAS
- Improved the legitimacy of wild generated Pokemon
- Prepared Old Sea Map event

- Fixed a duplicate move in a Battle Frontier pool set
- Fixed Pinball RS' dex completion so it no longer requires E-Reader exclusives
- Fixed the post-Contest artist cutscene being prevented by Lisia's cutscenes
- Fixed Reflexology's masssage not setting the 'pampered' memory
- Fixed collision errors: Mauville flat, Route 107
- Fixed certain trainer object 'pop-in' with clone object support
- Fixed Lax Mint's BP cost
- Fixed interacting with Secret Base posters the first time they're placed
- Fixed the AI using Pursuit while in semi-invulnerable states
- Fixed issue where npc Surf blob visibility was not synced with the object's
- Fixed taken Secret Base flag metatile not being marked as impassable
- Fixed issue with scrolling through unseen forms in the Pokedex
- Fixed drought weather persisting into Pokedex pages shown from DexNav
- Fixed typos: DNA pokedex description, hidden power description

## v1.0.6

- Reworked parties up to and including Route 115
- Hidden Power now always has 60 base power

- Fixed Knock Off removing items through Substitute
- Fixed tile and collision errors in Sea Spirit's Den, Route 117
- Fixed Serious Mint's item description
- Fixed issue where 10-character nicknames could be cut off in ability popups
- Fixed learnseets for Pikachus, Raichus, Sableye & Shedinja
- Fixed rematch gifts sometimes being blanked by item use in battle
- Fixed legendary birds / beasts respawning after being caught
- Fixed game crash with Mauville's Old Guy after visiting a Secret Base
- Fixed an issue where Rayquaza sometimes wouldn't revert from Mega Evolving during the Delta Episode
- Fixed an issue where the Mystic Ticket short code couldn't be redeemed before becoming Champion

## v1.0.5

- Bumped DexNav hidden mon probability to 25%
- Rustboro's Gym Guide now details that Roxanne has a full team
- Added Sea Spirit's Den, containing the legendary birds
- Holes in Secret Bases are automatically boarded over for free past Silver Rank
- Berry trees will never revert to empty soil, only to the sprouting stage
- Adjusted trainer parties up to Route 114
- Added a failsafe to re-gift the Eon Flute if it was somehow lost / missed
- Make per-stat EV limit 252 instead of 255 (except for glitch pokemon)

- Fixed bug where objects in Secret Bases could unload
- Fixed bug where the Shiny Charm couldn't be acquired without catching Jirachi
- Fixed Mach Bike not decelerating (instant deceleration is now unlocked with the Machro Bike)
- Fixed shiny star palette being freed too early in some circumstances
- Made Red Card, Eject Button, Eject Pack, etc no longer work in the Battle Arena
- RTC's reported day-of-week is now trusted, hopefully fixing issues with days advancing too quickly
- Fixed misaligned move tutor tables for the Mauville Old Guys
- Fixed the following pokemon being left behind when leaving event islands via the ferry
- Fixed issue where the only way to continue after capturing Deoxys was to watch the entire closing cutscene
- Fixed the ferry service being unavailable for event islands before the Delta Episode was cleared
- Fixed an elevation error where Mauville 1F counters could appear below the Bike
- Fixed various collision / tile errors: Pokemon Center, Secret Base, Pokemon League, Frontier Exchange
- Fixed bug where Match Call could accidentally call the Name Rater / Day-Care Man
- Fixed a few typos
- Fixed a stray pixel in the region map graphics

## v1.0.4

- Added even more trainer class OW gfx, thanks to shikashipx
- Allow resetting the clock in-game + time and day-of-week display
- Updated Pokemon Center layout slightly
- Allow flying to your Secret Base, if it is on a Route that can be flown to
- Added some of ORAS' Eon Ticket text / interactions
- Support shortened Wonder Codes
- Reworked trainers up to Slateport
- Added Day-Care Man to the PokeNav
- Added short notification when picking up an item fills the last slot in the Bag

- Fixed the Claw and Root Fossils being missable, if the Bag was full
- Added a test/workaround for rare GBA SP hardware issue
- Fixed level cap overflow issue for scaled trainer parties
- Fixed hatched eggs not correctly inheriting Ability and Poke Ball
- Fixed Battle Factory sometimes generating empty slots
- Fixed Pokedex game freeze when button mode L=A
- Fixed script error in Pacifidlog Town
- Fixed graphical bug with the PokeNav's region map
- Fixed trainer card badge rendering in Union Room
- Fixed transparency in Golbat icon
- Fixed Groudon Primal Reverting into Castform Sunny (lol)
- Fixed a missing failsafe when getting the Red and Blue Orbs
- Fixed some collision errors in Sky Pillar

## v1.0.3

- Reworked trainer teams up to Rustboro Gym (102, 104, Petalburg Woods)
- Fix substitute gfx when player has no pokemon
- Halve NPC IVs on Easy difficulty
- Cancelling a DexNav search now decreases the current chain by 1
- Fixed trainer position in Victory Road
- Fixed flag ordering for Mt. Pyre summit's old man
- Fixed some wrong warps/oopses in Space Center cutscenes
- Fixed tile/elevation oopses in Aqua Hideout, Sky Pillar, Granite Cave
- Fixed Secret Base trainer class rendering the wrong gender
- Make PP of held mon in the PC appear full
- Fixed Alolan Raichu & Raichu not having Surf in their learnset
- Fixed post-contest cutscene trigger for Lisia & Wallace
- Improved availability of Razor Fang and Dragon Scale
- Expanded Lavaridge Mart item selection slightly
- Fixed inaccessible item inside Abandoned Ship
- Match Call can now be accessed with 1 badge as intended
- Fixed Sap Sipper not blocking Bullet Seed

## v1.0.2

- Fixed bug with Revives in double battles
- Allowed DexNav to work inside dark caves
- Gave Obstagoon its correct cry
- Prevent Mega Stones from being (temporarily) lost to Knock Off, Thief, etc
- reworked dexnav shiny odds; they should almost exactly mirror ORAS, now
- allow 'un'bookmarking mons in DexNav
- When DexNav generates a shiny, make the icon appear shiny before encountering it
- Items used in battle are now counted correctly; blue flute, etc, no longer consumable
- fixed bug where Best Friends ribbon wouldn't count for the PokeNav's Ribbons function
- actually remove sheen limits to Pokeblock application
- fixed Route 123 boundary error
- fixed Custap Berry not activating
- fixed post-contest cutscenes being out of order (oops)
- re-added Draco Meteor to tutorable learnsets
- added one-time choice between an Ability Capsule and Ability Patch (see the old man at Ritzy Retail Remedies in Mauville)
- added a mint clerk to Mauville 1F
- fixed tile error for littleroot's light posts

## v1.0.1

- fixed bug where post-battle evolutions couldn't occur while nuzlocking
- fixed bug where pokemon in the pokedex could appear as shiny
- fixed sorting error messages when sorting empty pockets
- tried to make the save type visible to emulators like Delta and open_agb_firm; let me know if it works
- a few small tile errors
- fixed missing terminator on a string when you can't cut a tree

## v1.0.0

- Initial Release
