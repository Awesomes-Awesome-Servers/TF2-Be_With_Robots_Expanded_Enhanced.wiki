- `custom_viewmodel_set`
  - Enable custom viewmodels or not. Remember that players will have the option as to whether they want this enabled on their side or not. If you enable this before players join, they will have this preference set by default.
# Cooldown System
The plugin features a cooldown system with various properties that can be modified by creating a section `CooldownSystem`. The key names are as follows:
- `base_duration`
  - The time given for Basic Mode. In all other modes beyond, this is used as an initial value.
## Dynamic Performance Mode
These properties are only used when using Dynamic Performance Mode. It is its own section named `DynamicPerformanceMode` with the following key names:
- `kd_seconds_multiplicand`
  - The amount of seconds to add based on the player's KD if he suffered more than zero deaths.
- `seconds_per_kill_no_death`
  - The amount of seconds to add for each of the player's kills if he has zero or less deaths.
- `seconds_per_capture_flag`
  - The amount of seconds to add for each flag the player captured.
- `damage_for_one_second`
  - The amount of damage done by the player required to add one second.
- `damage_for_one_second_multiplier`
  - The multiplier for each second added from `damage_for_one_second`.
- `healing_for_one_second`
  - The amount of healing done by the player required to add one second.
- `healing_for_one_second_multiplier`
  - The multiplier for each second added from `healing_for_one_second`.
- `points_captured_sec`
  - The amount of seconds to add based on the amount of control points the player captured. Only a percentage of this amount is applied based on how many of the map's active control points the player captured.
- `invulnerable_deploy_sec`
  - The amount of seconds to add for if the player deployed the bomb while invulnerable.
- `seconds_per_successive_round_played`
  - The amount of seconds to add for each time the player won on Blue team consecutively.
### Aggression
The key names:
- `aggro_quit_scale`
  - How much of the player's aggression points are factored into the cooldown when changing teams.
- `aggro_for_one_second`
  - How many aggression points is needed to make up one second. Unlike other similar settings documented here, this one scales with the final value, and is not held by a threshold to meet.
- `aggro_for_one_second_multiplier`
  - How much to multiply the seconds by.
- `aggro_add_per_kill`
  - Amount of aggression points to add per kill.
- `aggro_damage_scale`
  - How much of the player's damage gets added to their aggression meter.
### Bomb Capture Rush
The key names:
- `watch_max_seconds`
  - How many seconds into the round to watch for fast bomb deployment.
- `cooldown_max_minutes`
  - How many minutes at most can be added for deploying the bomb too fast.
```
	"CooldownSystem"
	{
		"base_duration"	"379"
		
		"DynamicPerformanceMode"
		{
			"Aggression"
			{
				"aggro_quit_scale"	"0.07"
				"aggro_for_one_second"	"7"
				"aggro_for_one_second_multiplier"	"1.2"
				"aggro_add_per_kill"	"41"
				"aggro_damage_scale"	"0.82"
			}
			"BombCaptureRush"
			{
				"watch_max_seconds"	"209"
				"cooldown_max_minutes"	"64"
			}
			"kd_seconds_multiplicand"	"425"
			"seconds_per_kill_no_death"	"68"
			"seconds_per_capture_flag"	"187"
			"damage_for_one_second"	"3044"
			"damage_for_one_second_multiplier"	"10"
			"healing_for_one_second"	"1351"
			"healing_for_one_second_multiplier"	"1"
			"points_captured_sec"	"107"
   			"invulnerable_deploy_sec"	"4042"
   			"seconds_per_successive_round_played"	"1012"
		}
	}
```
> [!NOTE]
> The mode of the Cooldown System can be changed with the console variable [`sm_bwree_invader_cooldown_mode`](https://github.com/OfficerSpy/TF2-Be-With-Robots-Expanded-Enhanced/wiki/Console-Commands-and-Variables#console-variables).

> [!IMPORTANT]
> The main configuration file is not necessary, but without it there are no ways to modify the properties.