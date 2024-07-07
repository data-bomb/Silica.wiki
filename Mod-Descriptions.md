![Silica Logo](https://silicagame.com/_next/static/media/silica_logo.37ea77ee.svg)

## Admin Mod
Allows host to use `!addadmin` command and extends admin methods to the game's Player class for use with other mods
- Prerequisites: Ensure the Admin Extension is installed
- Install: Copy the `Si_AdminMod.dll` into your `Silica\Mods` directory
- Generates a config entry in your `Silica\UserData\MelonPreferences.cfg` file for `Admin_AllowTeamChatCommands`
- Admins are stored in the `Silica\UserData\admins.json` file
- Testing Status: Mostly tested

## AFK Manager
Allows `!afk <player>` and `!kick <player>` admin commands to soft-disconnect clients who are then free to rejoin within the server session.
- Install: Copy the `Si_AFKManager.dll` into your `Silica\Mods` directory
- Future Plans: Add timers with AFK counters to track players who are not on a team
- Testing Status: Limited testing

## Announcements
Automatically sends out pre-defined announcement text in the server chat at regular intervals.
- Install: Copy the `Si_Announcements.dll` into your `Silica\Mods` directory
- Store the server's announcements in a file called `announcements.txt` in your `Silica\UserData` directory with one line per announcement
- Generates config entries in your `Silica\UserData\MelonPreferences.cfg` file for `Announcements_SecondsBetweenMessages` (default: 420)
- Valid configuration options are integer values greater than 0

## Anti-Grief (Si_AutoKickNegativeKills)
Notifies everyone of team-kills in public chat and automatically kicks players who go below a certain kill point threshold
- Install: Copy the `Si_AutoKickNegativeKills.dll` into your `Silica\Mods` directory
- Generates a config entry in your `Silica\UserData\MelonPreferences.cfg` file for `AutoKickNegativeKillsThreshold`
- Valid configuration options are any negative number representing targeted negative kill threshold (default `-80`)
- Testing Status: Kick functionality has not been encountered/tested at this time. Everything else tested.

## Auto Teams Mode Select
Automatically selects the mode (e.g., Humans vs. Aliens) of your choice each time the listen server restarts. This is a must have for unattended operation and much more reliable than the initial approach of an AutoHotKey script.
- Install: Copy the `Si_AutoTeamsSelect.dll` into your `Silica\Mods` directory
- Generates a config entry in your `Silica\UserData\MelonPreferences.cfg` file for `VersusAutoSelectMode`
- Valid configuration options are `"HUMANS_VS_HUMANS"`, `"HUMANS_VS_ALIENS"`, or `"HUMANS_VS_HUMANS_VS_ALIENS"`
- Testing Status: Confirmed working

## Basic Banlist
Retains memory of kicked players across server instances in a Json file. Allows admins to both ban and unban players.
- Install: Copy the `Si_BasicBanlist.dll` into your `Silica\Mods` directory
- Bans are stored in the `Silica\UserData\banned_users.json` file
- Testing Status: Mostly tested. Kick GUI functionality has not been encountered/tested at this time. Everything else tested.

## Basic Team Balance
Only allows players to cause so much team imbalance; otherwise, this mod will deny the player's request to switch teams if it's too disruptive to balance. The maximum permissible imbalance (measured in player count difference between teams) is determined by a formula: `Ceiling((Current Server Player Count / Balance Divisor) + Balance Addend)`. There are separate team balance divisor and addends for two and three team versus variants in the config file.
- Install: Copy the `Si_BasicTeamBalance.dll` into your `Silica\Mods` directory
- Generates config entries in your `Silica\UserData\MelonPreferences.cfg` file for `TeamBalance_TwoTeam_Divisor` (default: 8.0), `TeamBalance_TwoTeam_Addend` (default: 1.0), `TeamBalance_ThreeTeam_Divisor` (default: 10.0), `TeamBalance_ThreeTeam_Addend` (default: 0.0), `TeamBalance_Prevent_EarlySwitching` (default: false), and `TeamBalance_Prevent_EarlySwitching_For_Seconds` (default: 360). 
- Valid divisor configuration options are any positive number (cannot be zero). Valid addend configuration options are any positive number (e.g., 1.5) or also zero. Valid configuration options are true/false for Prevent_EarlySwitching. Valid configuration options are any positive whole number (e.g., 300) for Prevent_EarlySwitching_For_Seconds.
- Testing Status: Mostly tested. Configuration options are currently untested.

The [default two-team balance plot in WolframAlpha](https://www.wolframalpha.com/input?i=plot%5Bceil%28x%2F8%2B1%29%2C+%7Bx%2C+0%2C+36%7D%5D). The x-axis represents the total number of players in the server while the y-axis represents the maximum difference between the teams before it's deemed to be an imbalance.

The [default three-team balance plot in WolframAlpha](https://www.wolframalpha.com/input?i=plot%5Bceil%28x%2F10%2B0%29%2C+%7Bx%2C+0%2C+36%7D%5D).

As an alternative, if the host would like to enforce a maximum of 2 player difference between teams on either two or three-team variants (regardless of the number of current players on the server), the divisor would be set to the maximum player count (36) and the addend would be set to 1. The [balance plot to enforce max 2-player differences](https://www.wolframalpha.com/input?i=plot%5Bceil%28x%2F36%2B1%29%2C+%7Bx%2C+0%2C+36%7D%5D).

When the Prevent_EarlySwitching is enabled (set to true) then it will prevent switches to another team for the first seconds (the number of seconds defined by Prevent_EarlySwitching_ForSeconds).

## Chat Silence
Allows admins with Mute power to be able to !silence and !unsilence
- Install: Copy the `Si_ChatSilence.dll` into your `Silica\Mods` directory
- Testing Status: Confirmed working

## Commander Management (Si_CommManagement)
Randomly selects a team's commander from the pool of qualified applicants when the round starts. Allows `!demote <team>` admin command as well as `!cmdrban <player>` which retains memory of players not allowed to play commander across server instances in a Json file. Prevents the same commander from being randomly chosen two consecutive rounds.
- Install: Copy the `Si_CommManagement.dll` into your `Silica\Mods` directory
- Bans are stored in the `Silica\UserData\commander_bans.json` file
- Testing Status: Commanders need to push T to re-select Commamder but their spot is being reserved by the server. Additional troubleshooting needed to make it a seemless promotion to commander.

## Default Spawn Units
Allows hosts to change the default spawn units based on the team's current tech tier level.
- Install: Copy the `Si_DefaultUnits.dll` into your `Silica\Mods` directory
- Generates config entries in your `Silica\UserData\MelonPreferences.cfg` file with the following defaults:
- DefaultSpawn_Human_TechTier_0: "Soldier_Scout"
- DefaultSpawn_Human_TechTier_I: "Soldier_Rifleman"
- DefaultSpawn_Human_TechTier_II: "Soldier_Marksman"
- DefaultSpawn_Human_TechTier_III: "Soldier_Marksman"
- DefaultSpawn_Human_TechTier_IV: "Soldier_Commando"
- DefaultSpawn_Alien_TechTier_0: "Crab"
- DefaultSpawn_Alien_TechTier_I: "Crab_Horned"
- DefaultSpawn_Alien_TechTier_II: "Wasp"
- DefaultSpawn_Alien_TechTier_III: "Wasp"
- DefaultSpawn_Alien_TechTier_IV: "Wasp"
- Testing Status: Confirmed working

## Eject Player
Allows admins to target a player and eject that player from the vehicle they're driving using the `!eject <player>` command
- Install: Copy the `Si_Eject.dll` into your `Silica\Mods` directory

## End Round
Allows `!endround` and `!endgame` admin commands to force the current round to end.
- Install: Copy the `Si_EndRound.dll` into your `Silica\Mods` directory
- Testing Status: Confirmed working

## Friendly Fire Limits
Configurable options for hosts to adjust percentages of friendly fire. The Unit to Unit multiplier controls how much damage a unit (e.g., creature, soldier, vehicle) does to a friendly unit. The Structure Non-Explosion multiplier controls how much damage is done by any damage type other than explosion to friendly structures. The Structure Explosion multiplier controls how much damage is done by just explosions to friendly structures.
- Install: Copy the `Si_FriendlyFireLimits.dll` into your `Silica\Mods` directory
- Generates config entries in your `Silica\UserData\MelonPreferences.cfg` file for `FriendlyFire_UnitAttacked_DamageMultiplier` (default: 0.05), `FriendlyFire_StructureAttacked_DamageMultiplier_Exp` (default: 0.65), `FriendlyFire_UnitAttacked_DamageMultiplier_Exp` (default: 0.8), and `FriendlyFire_StructureAttacked_DamageMultiplier_NonExp` (default: 0.15)
- Valid configuration options are decimal values between 0.0 and 1.0
- There is also a separate config option for `FriendlyFire_Passthrough_Harvester_Damage` which accepts either true or false

## GamePriority (https://github.com/MintLily/GamePriority/releases)
Can automatically change the priority of the game executable upon launch
- Install: Copy the `GamePriority.dll` into your `Silica\Mods` directory
- Generates a config entry in your `Silica\UserData\MelonPreferences.cfg` file for `SetGamePriorityToHigh`
- Valid configuration options are `true` or `false`
- Testing Status: Confirmed working

## Headquarterless Humans Lose
Just like the Alien team losing their last Nest, when a Human team loses their last HQ then they are eliminated from the round.
- Install: Copy the `Si_HQlessHumansLose.dll` into your `Silica\Mods` directory
- Testing Status: Confirmed working

## Logging
Generates a log file in the Half-Life Log Standard format and replicates the log details to the server console.
- Install: Copy the `Si_Logging.dll` into your `Silica\Mods` directory
- Logs are stored in the `Silica\UserData\logs\` directory with filenames in the format `LyyyyMMdd.log`
- Testing Status: Several bugs need to be addressed that prevent some current log entries from succeeding.

## Mapcycle
Automatically changes the map 20 seconds after the round ends to the next map in the cycle
- Install: Copy the `Si_Mapcycle.dll` into your `Silica\Mods` directory
- Launch the game then close it. This generates a `mapcycle.txt` file in your `Silica\UserData` directory
- Modify the mapcycle as desired. Repeating maps within the mapcycle is acceptable to make some maps more common than others.
- Note: Changing the mapcycle file currently requires a game restart for the change to be recognized.
- Testing Status: Users report extremely dark screens after the map change. May not be suitable for servers at this time until the underyling cause is fixed.

***

## Repair Facility
Creates a repair zone for Human vehicles at Light Vehicle Factories. Each Light Vehicle Factory has two human-sized doors that open, and to begin repairing vehicles players will need to park the vehicles next to either of the two doors.

![image](https://github.com/data-bomb/Silica/assets/13811329/72fb422e-b1be-4973-ba35-d316fe18a277)

### Preferences

In addition to creating a vehicle repair capability, the mod also allows fine-tuning of all of the repair rates that are built into the game. The default rates are the ones that are set in the base game (as of game version 0.8.57). Each preference value is the percentage of the unit's total health that will be healed every healing cycle. The game and the mods healing cycle is set to trigger once every 5 seconds. (e.g., 1.15% is represented as 0.015). Valid values range between 0.0 and 1.0; although, only smaller values are practical to avoid nearly unkillable unit types.
* `RepairFacility_HumanInfantry_HealRate` (default: 0.015)
* `RepairFacility_Alien_SmallUnit_HealRate` (default: 0.02)
* `RepairFacility_Alien_MediumUnit_HealRate` (default: 0.012)
* `RepairFacility_Alien_LargeUnit_HealRate` (default: 0.01)
* `RepairFacility_Alien_Queen_HealRate` (default: 0.01)
* `RepairFacility_Alien_Structure_HealRate` (default: 0.01)
* `RepairFacility_HumanVehicle_HealRate` (default: 0.035)

***

## Resources
Provides a way to adjust the starting resources for aliens versus human-based teams. This option is made available to hosts to allow dialing in some balance to the games as balance can shift drastically during development. It also provides a non-cheat admin command to adjust resources up to the resource capacity of a team (e.g., the command cannot be used to provide 99999 resources to a team like the built-in cheat command does).

### Admin Commands
* `!resources <amount> [optional:<teamname>]`

### Preferences
* `Resources_Humans_StartingAmount` (default: 11000)
* `Resources_Aliens_StartingAmount` (default: 9000)

***

## Spawn Configs
Allows admins to create elaborate scenarios or simply save and restart a match at a given point (with limitations). Structures/units can be created the normal way, using console cheats, or using the `!spawn <classname>` command (where valid classnames can be found by typing `spawn` in console)
- Limitations: Currently only structures (along with tech tier status) and units are saved. Bunker capture status, resources mined, and locations of random structures like bunkers and balterium and biotics are not saved yet.
- Install: Copy the `Si_SpawnConfigs.dll` into your `Silica\Mods` directory
- `!saveconfig <name>` will generate a config entry of all current structures/units at `Silica\UserData\SpawnConfigs\<name>.json`
- `!loadconfig <name>` will remove all current structures/units and load the structures/units from the specified config file
- `!addconfig <name>` will keep all current structures/units and add the structures/units from the specified config file

## Surrender Command
Allows each team's commander to use a `!surrender` command to give up early
- Install: Copy the `Si_SurrenderCommand.dll` into your `Silica\Mods` directory
- Testing Status: Confirmed working
