# Haunted Heist
Files from the indie game Haunted Heist.\
This repository was created by the Haunted Heist lead dev, [@BeanTheAlien](https://github.com/BeanTheAlien/).\
This is most of the build of the game.

# Other Info
This repo will provide info for many things, such as:
- Early access keys
- Game wiki
- Roadmap
- Sale dates
- ...and more

# Attributions
- Ben Goldstein - Lead Developer
- honker - Lead Artist & 3D Modeler
- Piper Hill - Voice Actor for Goth Girl

# Changelog
## 0.1.0 pre-alpha
- Started adding basic events

## 0.2.0 pre-alpha
- Added more complex events
- Updated to events linked to keys

## 0.3.0 pre-alpha
- Added UI widgets

## 0.3.1 pre-alpha
- Moved main screen to a separate level

## 0.3.2 pre-alpha
- Updated script to handle main screen

## 0.3.3 pre-alpha
- Updated widgets

## 0.4.0 pre-alpha
- Added AI enemies
- Enemies chase you
- Enemies ragdoll on death
- Enemies no longer have collision after death
- (bug) Enemies have extreme knockback
- (bug) Enemies have unrealistic vision
- Started patrol feature
- (roadmap) Jumpscare feature
- (roadmap) Roaming feature
- (bug) Chase, patrol, or roam enemy decision path required

## 0.4.3 pre-alpha
- Created beta patrol feature
- (roadmap) Random turning event
- (roadmap) Player death event

## 0.5.0 pre-alpha
- Beta random turning event released

## 0.6.0 pre-alpha
- Jim v1.0.0 finished and released
- (bug) Fix all events for enemies
- (roadmap) Total enemy rework to solve behavior bugs

## 0.4.0 pre-alpha
- Reversion required due to broken pawn sensing

## 0.4.7 pre-alpha
- Resolving previous content issues

## 0.5.3 pre-alpha
- Enemies now have proper tracking using a raycast and pawn sensing combination
- (bug) Enemy patrol continually repeats and overrides previous instructions

## 0.5.5 pre-alpha
- Enemies now have a work in progress basic action system

## 0.6.0 pre-alpha
- Re-added Jim v1.0.0

## 0.6.1 pre-alpha
- Fixed enemy patrol pathing
- (roadmap) Reworked random turn event

## 0.7.0 pre-alpha
- Released initial Beta death sequence

## 0.8.0 pre-alpha
- Released item interaction system
- (roadmap) Haunted items that trigger horde effect

## 0.8.1 pre-alpha
- Modified interaction to use standard fire for throwing, prevents fire while holding object

## 0.8.4 pre-alpha
- Player now has health
- Enemies now deal damage, 150 unit attack range, gain one attack chance every 3 seconds

## 0.8.5 pre-alpha
- Beta horde feature completed

## 0.8.6 pre-alpha
- Added some sounds
- Fixed some bugs
- Added new tank enemy

## 0.8.8 pre-alpha
- Added flashlight
- Added world manager

## 0.8.9 pre-alpha
- Added simple console system

## 0.8.10 pre-alpha
- Updated the console

## 0.8.11 pre-alpha
- Added noclip and flight

## 0.8.12 pre-alpha
- Added class-based destruction for console

## 0.8.13 pre-alpha
- Added more console commands

## 0.8.14 pre-alpha
- Added simple blood effect on screen when player is damaged
- (bug) Resolve blood screen removal on death

## 0.8.22 pre-alpha
- Fixed generation system
- Fixed render distance offload system
- Added random turning event for ghosts

## 0.8.23 pre-alpha
- Added wandering event for ghosts.

## 0.8.25 pre-alpha
- Fixed some errors.
- Added jump command to console.
- Added Shop level and Shop Radio.

## 0.8.26 pre-alpha
- Updated the model for Room1.

## 0.8.27 pre-alpha
- (bug) Enemy events are not working as intended.
- (bug) Room offload fails to destroy rooms.

## 0.8.28 pre-alpha
- Updated the shop.

## 0.8.29 pre-alpha
- Made various changes.

## 0.8.30 pre-alpha
- Added an ammunition system.

## 0.8.31 pre-alpha
- Raised the Tank health from 50 ⇒ 100.
- Raised Horde event spawn from 15 ⇒ 20 - 40.

## 0.9.0 pre-alpha
- Overhauled the room spawning system.

## 0.9.1 pre-alpha
- Added work in progress crowbar component.
- Started updating enemies to use enemy base.

## 0.9.2 pre-alpha
- Finished porting enemies to enemy base.
- Resolved some errors.

## 0.10.0 alpha
- Ported engine version from Unreal Engine 5.2 ⇒ Unreal Engine 5.6.
- Began overhaul on ghost AI system to State Tree.

## 0.10.1 alpha
- Added Big Boss actor.
- Crowbar correctly damages enemies.
- Added support for weapon switching.

## 0.10.2 alpha
- Continued development for weapon switching.
- Updated weapon switch to have a central weapon component instead of separate components.
- (bug) Weapon component does not properly deload skeletal meshes.
- Ported most weapon content to the central component.
- (roadmap) Medkit item to heal player after taking damage.

## 0.10.3 alpha
- (bug) Weapon component does not properly switch weapons.
- (bug) Pickups do not properly load weapons.

## 0.10.4 alpha
- Updated weapon component.

## 0.10.5 alpha
- Further development and patching for the inventory system.

## 0.10.6 alpha
- Changed development direction for inventory system to use has weapon booleans, weapon struct array and equip event with input for keys to map to equip indexes.
- (roadmap) The shotgun will have an iron sight because iron sights are badass.

## 0.10.7 alpha
- Input key maps to index, equip uses weapon struct array, ported some old variables over to Player, the attack event will now switch on the current equip index.

## 0.10.8 alpha
- Minor patch to use is valid index on equip check. Implemented to resolve future errors.

## 0.11.0 alpha
- Major update. Weapon inventory-style now functions. Crowbar does not position in the correct spot.
- (roadmap) Add specific weapon pickup triggers.

## 0.11.1 alpha
- Updated player logic to cancel reloading if fired, minor changes within testing of player holding object before continuing logic flows. Added shotgun and crowbar pickup.

## 0.11.2 alpha
- Overhauled room spawn system and applied a 430 unit gap between spawns.

## 0.11.3 alpha
- Added teleport trigger and red cube that summons rooms.

## 0.11.4 alpha
- Started fixing rooms, added props.

## 0.11.5 alpha
- Added Häuser/House (unfinished). Added prop/Bed.

## 0.11.6 alpha
- Updated house. Added spinning fish 10 hours media plate.

## 0.11.7 alpha
- Updated interacted event to provide a reference to the player, the hit component and the name of the hit bone.
- Added sofa. Interacting with the sofa will put you on top of it.

## 0.11.8 alpha
- Updated house and door. Added fridge.

## 0.11.9 alpha
- Added an oven.

## 0.11.10 alpha
- Added fall damage.

## 0.11.11 alpha
- Started adding WeatherManager.
- Added rain Niagara system to be implemented by WeatherManager.

## 0.11.12 alpha
- Implemented rain system.
- Updated WorldManager to add SetTimeStormy.

## 0.11.13 alpha
- Implemented medkit weapon.

## 0.11.14 alpha
- Added GetTime function for WorldManager.
- Started implementing graveyard.

## 0.11.15 alpha
- Worked on graveyard.
- (bug) Door does not open. Need to fix.

## 0.11.16 alpha
- Improvements to graveyard; made graveyard gate an actor.
- Fixed door not opening error.

## 0.11.17 alpha
- Added House1.

## 0.11.18 alpha
- Added Journal/JEntry, Journal/JournalUI.

## 0.12.0 alpha
- Finally changed the shotgun to a pellet-based system.

## 0.12.1 alpha
- Added velocity application per bullet impact.
- Added scream sound upon falling 50,0f.
- Fixed scream sound to be destroyed upon landing.
- Added swing sound to crowbar swing.
- Added Test Enemy Hit event for raycasts; changed content to use it.

## 0.12.2 alpha
- Started implementing Game Instance.
- Added Shop Upg spawning.

## 0.12.3 alpha
- Fixed ExtraBullet to call parent.
- Player goes to shop on death, added exit to shop.

## 0.12.4 alpha
- Add `Util` class.
- Update rotation and position of `ShopUpg` to be `Rotator(0, 0, 90)` and offset `Vector(0, 60, 0)`.

## 0.12.5 alpha
- Change `ShopUpg::Expend` to save the new tokens.

## 0.12.6 alpha
- Shotgun knocks player back on fire.

## 0.12.7 alpha
- Add `shottykbmarkaplier` and `shottykbzombie`.
- Save `shottykbmarkaplier` and `shottykbzombie` to the game save.
- Add `Not0F` and `RealValF` to game save.

## 0.12.8 alpha
- Add `Util::Kill`, `Util::Revive`, `Util::__BaseActorMurder`.
- Add `Loot::Eat`, `Loot::Regurgate`, `Loot::init`, `Loot::dolladollavalue`, `Loot::bigfreakinhorse`.

## 0.12.8.1 alpha
- Start adding `Player` movement speed contributions by total backpack horse.

## 0.12.9 alpha
- Movement speed is affected by horse contributions.
- Movement speed is updated following attainment or regurgation of loot.

## 0.12.9.1 alpha
- Minor bug fix to properly apply new max movement speed upon the calculation of the movement speed, per sum of horse contributions.

## 0.12.9.2 alpha
- Add `BoostShot` upgrade, `IntenseKnockback` upgrade.
- Increase token gain from `Tank` kills from `1` => `5`.
- Increase `Player::tokens` from `10` => `1000`.
- Fix an error in `ShopCreateUpgs` that caused it to create `i` upgrades at a position.

## 0.12.9.3 alpha
- Add `Player::shottykbxen`.
- Fix bug that caused `GameSaver::shottykbzombie` to not be saved.
- Save `GameSaver::shottykbxen`.
- Adjust knockback application to have x-axis knockback, multiplied by `Player::shottykbxen`.

## 0.12.9.4 alpha
- Add `Blunderbuss` upgrade.

## 0.12.9.5 alpha
- Add `DoomShell` upgrade.
- Add `Player::pain`.
- Update `GameSaver` to save `Player::pain`.

## 0.12.9.6 alpha
- Add `Gigantes` with `health=500`, `nextAtkTime=7` and `tokens=15`.
- Use "metal_tank_theme.mp3" for theme.
- TODO: currently inherits tank sfx, need new sfx for gigantes
- TODO: also add sfx for tank and other ghosts

## 0.13.0 alpha
- Add newer AI systems.
- Add `aictrl/` path with `BB_AIBord`, `BP_AI2`, `BP_AICtrl`, `BPI_Murder`, `BT_AITree`, `BTService_Locate`, `BTTask_Attack`, `BTTask_Rome`.
- TODO: adjust existing enemies to use newer AI system

## 0.13.1 alpha [Smorter AIs Update]
- Change existing enemies to use the newer AI system.
- Update `Player` to reflect changes.
- General overhauls to enemy handling.

## 0.13.1.1 alpha
- Fix a bug that caused `bgmhandle` to be auto-cleaned.
- Fix a bug that caused weapons to not function against the new AI system.
- TODO: change Gigantes to properly throw things
- TODO: change to have multiple trees instread of 1
- TODO: adjust vision appropriatly
- TODO: make enemies turn if the player was newly seen

## 0.13.1.2 alpha
- Add `min1`, `max1`, `min2`, `max2`.
- Adjust mins and maxs to properly allow throwing.

## 0.13.1.3 alpha
- Update player handling for cars.

## 0.13.2 alpha
- Minor changes to Pipe Bomb handling.
- Add `zebra/NS_Boom`.

## 0.13.2.1 alpha
- Start moving interaction content to `zorp/PeterGriffinComponent`.

## 0.14.0 alpha
- Introduce logic for hiding.
- Handle hiding-based player interaction.
- Add `props/hididng/`.
- Add `Closet` hiding location.
- Update `BTService_Locate` to terminate if the player is hiding.

## 0.14.0.1 alpha
- Add `save` event to save game to `GameSaver`.

## 0.14.0.2 alpha
- Add `zebra/NS_Beam`.
- Try to update player shotgun fire; changes reverted.

## 0.14.0.3 alpha
- Start adding `Bleed` status effect.
- Add `b/Countdown`.
- Add `trib/Trigger`, `trib/BleedTrigger`.
- TODO: fix bleed trigger

## 0.14.0.4 alpha
- Fix a bug that causes `Bleed` to not trigger.

## 0.14.0.5 alpha
- Add new `Behavior Tree` named `BT_AITree_Stationary`.
- Rename `BT_AITree` => `BT_AITree_Patrol`.

## 0.14.1 alpha
- Add generic `MostlyPainManagement` interface cast for player attacking.
- Create `BP_NPCC` which extends `Character`.
- Change `JimNPC` to child `BP_NPCC`.
- Create `GothGirlNPC` which extends `BP_NPCC`.
- TOOD: add stuff to ggnpc.

## 0.14.1.1 alpha
- Fix `JimNPC` to use `SKM_Manny_Simple` instead of `SKM_Quinn_Simple`.

## 0.14.1.2 alpha
- Fix `JimNPC` removing "npc" tag.
- Replace actor has tag for "jim" with generic "npc" tag check.

## 0.14.1.3 alpha
- Fix disconnected "Add To Viewport" and "Set Input Mode Game And UI" nodes.

## 0.14.2 alpha
- Create `UWidget` `GothGirlInit` in `ui/gothgirl`.
- Add `widger` event to `GothGirlInit`, which controls `globalWidgetRef`.

## 0.14.3 alpha
- Create `GothGirlState` enum.
- Create `GothGirlTakeState` interface for blueprints to implement and accept state through `accept` method.

## 0.14.4 alpha
- Create `DV_GothGirl`.
- Move some audio/interfaces/enum to `GothGirl` folder.

## 0.14.5 alpha
- Add `ggMiddleman` to `Player`.
- Add `state` to `GothGirlNPC`.
- State accessors through `GothGirlNPC`.

## 0.14.6 alpha
- Pass `state` to `accept` on new widget.
- TODO: create sibling widgets for other options (only have one for "About Goth Girl..." rn)

## 0.14.7 alpha
- Add `GothGirlAboutTom`.
- Add `GothGirlAboutManor`.
- TODO: add other sibling widgets
- TODO: Whalebomb Update (move bloated Player content to `Game Instance` and `Subsystem` (but ss needs cpp, so prolly just gi for now))

## v0.14.7.1 alpha [whalebomb]
- Unrelated bug fixes: change `GameSaver` to not be a `GameInstance`, change to `SaveGame`; fix dependencies of `GameSaver`, replace stale `HHSaveSlot` references with `GameSaver`; fix `restore` call.

## v0.14.8 alpha [whalebomb]
- Deprecate middleman variables, adjust other BPs accordingly.
- Set global Game Instance type to `HHGame`.

## v0.14.8.1 alpha [whalebomb]
- Fix access none error in Room Manager.

## v0.14.9 alpha [whalebomb]
- Move `TriggerHorde` to `HordeManager`.
- Move various armory-related methods to `GunManager`.
- Move some assets to their proper folders, or create new ones where they don't have a 'proper' folder.

## v0.14.10 alpha [whalebomb]
- Finish moving content.
- TODO: fix shotgun not shooting properly, fix shotgun rotation on pickup

## v0.14.11 alpha [whalebomb]
- Fix shotgun not working properly
- TODO: fix shotgun killing player