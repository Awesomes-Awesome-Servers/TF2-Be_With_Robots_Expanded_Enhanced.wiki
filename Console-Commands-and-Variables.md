All commands can be used with `!` replacing `sm_` in chat.
# Regular Commands
Command | Note
| - | -
`sm_bwr`<br>`sm_joinblu`<br>`sm_joinblue` | Attempt change to team Blue.
`sm_joinred` | Change to team Red.
`sm_viewnextrobot`<br>`sm_nextrobot` | Displays the next robot menu.
`sm_robotmenu`<br>`sm_rm`<br>`sm_nextrobotmenu` | Displays a menu to change the next robot template you will use.
`sm_newrobot`<br>`sm_nr` | Force a reselection of the next robot.
`sm_robotspawn`<br>`sm_rs` | Attempt to spawn as the next robot now.
`sm_newspawnpoint`<br>`sm_newspawnarea`<br>`sm_newspawn`<br>`sm_ns` | Teleports you to a new spawn point, if possible.

# Admin Commands
Command | Note
| - | -
`sm_bwree_berobot` | Turn the target robot player(s) into a specified template by type and ID.
`sm_bwree_robots` | List all currently parsed robots under a specified type into console.
`sm_bwree_setcooldown` | Set the ban time of playing as a robot to this specified amount.
`sm_bwree_viewcooldowns` | View the currently stored ban time data.
`sm_bwree_debug_waveicons` | List all currently stored wave icons read from the wavebar.
`sm_bwree_debug_playerstats` | Output the tracked statistics of a specified player.
`sm_bwree_debug_sentrybuster` | Show Sentry Buster spawning eligibility.
`sm_bwree_debug_wavedata` | Show internal data about the current wave.
`sm_bwree_debug_damagers` | Show who damaged us within the past 60 seconds.
`sm_bwree_debug_pushers` | Show who pushed us in the last 60 seconds.

# Console Variables
Command | Default Value | Note
| - | :-: | -
`sm_bwree_robot_spawn_time_min` | 12 | Minimum respawn time for robot players.
`sm_bwree_robot_spawn_time_max` | 12 | Maximum respawn time for robot players.
`sm_bwree_robot_taunt_mode` | 0 | How taunting is handled for robot players.<br>0 = None<br>1 = _Unused_<br>2 = Strictly behavioral for upgrading the bomb<br>3 = Strictly behavioral for all forms of taunting
`sm_bwree_bomb_upgrade_mode` | 2 | Bomb upgrade mode.<br>0 = Disabled<br>1 = Manual<br>2 = Automatic
`sm_bwree_cosmetic_mode` | 1 | Robot cosmetic mode.<br>0 = No cosmetics<br>1 = Allow cosmetics only on your own loadouts<br>2 = Always allow cosmetics
`sm_bwree_max_invaders` | 4 | Maximum amount of robot players allowed.
`sm_bwree_min_players_for_giants` | 6 | Required amount of Red players to be eligible to spawn as giant robots.
`sm_bwree_allow_movement` | 1 | Allow robot players to move between rounds.
`sm_bwree_allow_readystate` | 0 | Allow robot players to change their ready state.
`sm_bwree_allow_drop_item` | 0 | How robot players can drop the flag.<br>-1 = Cannot drop at all<br>0 = Cannot drop after bomb stage 2<br>1 = Can always drop regardless
`sm_bwree_allow_buyback` | 0 | Allow robot players to buyback into the game.
`sm_bwree_player_robot_template_mode` | 0 | How robot templates are used for robot players.<br>0 = Default<br>1 = Use templates based on the current MvM mission wave
`sm_bwree_edit_wavebar` | 1 | Modify the wavebar based on the robot players.
`sm_bwree_drop_credits` | 1 | How robot players drop credits.<br>0 = Don't drop credits<br>1 = Drop credits akin to mission bots<br>2 = Drop distributed credits
`sm_bwree_invader_cooldown_mode` | 2 | The mode the cooldown system uses.<br>0 = Disabled<br>1 = Standard<br>2 = Dynamic Peformance
`sm_bwree_flag_max_hold_time` | 30.0 | Maximum time (in seconds) a robot player can hold the flag in spawn before action is taken.
`sm_bwree_flag_idle_deal_method` | 1 | How to deal with idle bomb carriers.<br>0 = Disabled<br>1 = Make player drop flag or suicide<br>2 = Make player leave spawn
`sm_bwree_robot_template_file` | robot_standard.cfg | Standard robot template file.
`sm_bwree_robot_giant_template_file` | robot_giant.cfg | Giant robot template file.
`sm_bwree_robot_gatebot_template_file` | robot_gatebot.cfg | Gatebot robot template file.
`sm_bwree_robot_gatebot_giant_template_file` | robot_gatebot_giant.cfg | Gatebot giant robot template file.
`sm_bwree_robot_sentrybuster_template_file` | robot_sentrybuster.cfg | Sentry Buster robot template file.
`sm_bwree_robot_boss_template_file` | robot_boss.cfg | Boss robot template file.
`sm_bwree_robot_giant_chance` | 10 | Chance that the robot player can spawn as a giant robot.
`sm_bwree_robot_gatebot_chance` | 25 | Chance that the robot player can spawn as a gatebot robot.
`sm_bwree_robot_own_loadout_chance` | 25 | Chance that the robot player can spawn as a your own loadout robot.
`sm_bwree_robot_menu_allowed` | 0 | Allow robot players to use the robot menu.
`sm_bwree_robot_menu_cooldown` | 30.0 | Base cooldown before the robot player can use the robot menu again after selecting a standard robot template. Set to -1 to disable the cooldown entirely.
`sm_bwree_robot_menu_giant_cooldown` | 60.0 | Base cooldown before the robot player can use the robot menu again after selecting a giant robot template. Set to -1 to disable the cooldown entirely.
`sm_bwree_engineer_teleport_method` | 0 | How robot engineer is allowed to teleport.<br>0 = Default teleporting<br>1 = Display menu with options
`sm_bwree_spy_teleport_method` | 0 | How robot spy is allowed to teleport.<br>0 = Default teleporting<br>1 = Display menu with options
`sm_bwree_robot_teleporter_mode` | 1 | How robot teleporters function.<br>0 = Use most recently used<br>1 = Use random teleporter (akin to the game's actual populator spawning)<br>2 = Use teleporter closest to random flag<br>3 = Use teleporter closest to flag closest to capture zone