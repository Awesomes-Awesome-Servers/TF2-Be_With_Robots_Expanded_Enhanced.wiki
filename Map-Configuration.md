Map configuration in this plugin is entirely optional, but using them can establish a bit more control for certain mechanics.
# Settings
These are individual settings that can be changed by creating the section `Settings` and with the following KeyValues
- `giant_scale`
  - The max scale giant robots are allowed to be. Set to -1 for no limit.
```
	"Settings"
	{
		"giant_scale"	"1.75"
	}
```
# Override Spawn Points
By default, the plugin will use any spawn points on the map it deems valid for invaders. Spawn points can be overrode for specific type of robots. To do this, create the section `SpawnPoints`, and for each type whose spawn you want to override, add KeyValue of its name and list the names of the spawns separated by a comma as the value.
##### Valid Robot Types
- `standard`: Used for standard robots
- `giant`: Used for giant robots
- `sniper`: Used for Mission Sniper robots
- `spy`: Used for Spy robots
```
	"SpawnPoints"
	{
		"standard"	"spawnbot"
		"giant"	"spawnbot,spawnbot_giant"
		"sniper"	"spawnbot_mission_sniper"
		"spy"	"spawnbot_mission_spy"
	}
```
Not every type has to have defined spawns. Any that are omitted fallback to the default method of searching for spawns.
# Custom Engineer Hint Locations
The plugin will automatically scan for Bot Hint Engineer Nest locations when loading a map. You can add new locations (without spawning an entity). To add new locations, create the section `EngineerHintPosition`, and for each new section in it, add KeyValue `origin` with the value being a coordinate of the spot's location in the map.
```
	"EngineerHintPosition"
	{
		"1"
		{
			"origin"	"-668 2629 313"
		}
		"2"
		{
			"origin"	"594 1805 506"
		}
	}
```