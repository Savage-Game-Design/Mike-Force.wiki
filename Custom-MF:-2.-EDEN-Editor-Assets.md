The following things need to be changed with due care and attention in the editor
## Modules

The following modules are necessary for base mission gameplay. For more information on each of the modules, refer to the modules category in the SOG PF wiki: https://wiki.sogpf.com/index.php/Category:Modules

![image](https://github.com/user-attachments/assets/9b186504-a8ed-4eaf-85dc-50f49cb3c509)

## Team Bases

![20A05F~1](https://github.com/user-attachments/assets/2045fbc6-0abe-4891-b48a-fb7d8a85e315)

### Respawns

A respawn is defined by a map marker with a variable name field that matches the `mf_respawn_teamname` pattern -- example: `mf_respawn_greenhornets`

![image](https://github.com/user-attachments/assets/0015f8c1-3ffe-4a96-8470-351b6ca7735f)

To add additional respawns for another team, you need to add a new team class in the [`configs\subconfig\teams.hpp` file](https://github.com/Savage-Game-Design/Mike-Force/blob/development/mission/config/subconfigs/teams.hpp). Use the new class's name as the basis for a new respawn point.

Example: to add a new respawn map marker with the variable name `mf_respawn_devteam`, add the following class to the end of `configs\subconfig\teams.hpp`
```hpp
// will inherit everything except the names from the MikeForce team
class DevTeam: MikeForce {
  name = "Dev Team [Admin]";
  shortname = "Dev Team";
};
```

### Duty Officers

![image](https://github.com/user-attachments/assets/4fcb00b4-0ab7-41a1-a949-5f39c84195e4)

Duty Officers are handled by a map marker following the pattern: `duty_officer_teamname`

As per respawn markers, the team needs to exist in [`configs\subconfig\teams.hpp` file](https://github.com/Savage-Game-Design/Mike-Force/blob/development/mission/config/subconfigs/teams.hpp) before a new duty officer can be created for the team's base area. 

Example: to add a new duty officer with the variable name `duty_officer_devteam`, add the following class to the end of `configs\subconfig\teams.hpp`
```hpp
// will inherit everything except the names from the MikeForce team
class DevTeam: MikeForce {
  name = "Dev Team [Admin]";
  shortname = "Dev Team";
};
```

Important note on the rotation of the duty officer map marker -- the duty officer will face in whichever direction the map marker is 'facing'. Hold Left Shift then drag the map marker to make sure it is rotating in the correct direction.

### Arsenals

Relatively simple. Put down whatever object you want as an arsenal, then sync the object to the `White-listed Arsenal` module.

![image](https://github.com/user-attachments/assets/5b94ffd4-bb46-4f43-9efb-664294d0066d)

### Teleporters

![image](https://github.com/user-attachments/assets/67bee200-1290-4efb-98e3-65a54ed51ef5)

Teleporters are not based on the `teams.hpp` config file. Instead, they're based on the map specific [`maps\MAP_NAME\map_config\teleporters.hpp`](https://github.com/Savage-Game-Design/Mike-Force/blob/development/maps/cam_lao_nam/map_config/teleporters.hpp) configuration file. You will need to add a config class in both the `objects` and `destination` classes.

Example: to add a new teleporter with the variable name `vn_mf_devteam_teleporter`, which players can teleport to from all the other base mission teleporters, change `maps\MAP_NAME\map_config\teleporters.hpp` to match the following
```hpp
class objects
{
	class vn_mf_greenhornets_teleporter 
	{
		destinations[] = {"mikeforce_base", "acav_base", "spiketeam_base", "devteam_base"};
	};

	class vn_mf_spiketeam_teleporter
	{
		destinations[] = {"mikeforce_base", "acav_base", "greenhornets_base", "devteam_base"};
	};

	class vn_mf_mikeforce_teleporter
	{
		destinations[] = {"spiketeam_base", "acav_base", "greenhornets_base", "devteam_base"};
	};

	class vn_mf_acav_teleporter
	{
		destinations[] = {"mikeforce_base", "spiketeam_base", "greenhornets_base", "devteam_base"};
	};

	class vn_mf_devteam_teleporter
	{
		destinations[] = {"mikeforce_base", "spiketeam_base", "acav_base", "greenhornets_base"};
	};
};

class destinations
{
	//
	// ... other destination classes ...
	//

	class devteam_base
	{
		// can replace this with a valid path to any suitable paa image
		image = "\vn\ui_f_vietnam\ui\wheelmenu\img\icons\vn_ico_mf_tel_spikebase_ca.paa";
		// map marker where players are teleported to -- doesn't need to be a respawn map marker!
		position_marker = "mf_respawn_devteam";
	};
};
```

### Trashcans (Arsenal cleanup)

![image](https://github.com/user-attachments/assets/4ae273d1-5497-4d5f-b4ac-37ec637b11ce)

Players leave a lot of junk laying on the ground when trying on various kits and gear. Trash cans can be used by players to trigger an action which deletes all `GroundWeaponHolder`s within a 20 metre radius.

To make trash cans functional there must be a related `Arsenal` map marker nearby (the variable name must start with `arsenal`)

![image](https://github.com/user-attachments/assets/e72e9aa6-0415-42ba-8d3a-f86344c54012)

The trashcan object itself must have a variable name following the pattern `arsenal_cleanup_N` where `N` is a number (`N` must not be greater than the number of arsenals -- can only have one trash can per arsenal).