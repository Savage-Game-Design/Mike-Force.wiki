these are a collection of admin console commands i've found useful during development. 

some of these may be helpful for people who run their own servers too.

1. [misc](https://github.com/Savage-Game-Design/Mike-Force/wiki/Useful-development-console-commands#misc)
2. [ai](https://github.com/Savage-Game-Design/Mike-Force/wiki/Useful-development-console-commands#ai)
3. [zone tasks](https://github.com/Savage-Game-Design/Mike-Force/wiki/Useful-development-console-commands#zone-tasks)
4. [db persistence wipe](https://github.com/Savage-Game-Design/Mike-Force/wiki/Useful-development-console-commands#db-persistence-wipe)
5. [map markers](https://github.com/Savage-Game-Design/Mike-Force/wiki/Useful-development-console-commands#map-markers)
6. [sites](https://github.com/Savage-Game-Design/Mike-Force/wiki/Useful-development-console-commands#sites)
7. [vehicle spawn points](https://github.com/Savage-Game-Design/Mike-Force/wiki/Useful-development-console-commands#vehicle-spawn-points)

----
### misc

Disable player damage
```sqf
player allowDamage false
```

Reset survival stats (hunger/thirst/snakebite/dysentery)
```sqf
["eatdrink", [1,1,"vn_prop_med_antivenom"]] call para_c_fnc_call_on_server; 
["eatdrink", [1,1,"vn_prop_med_dysentery"]] call para_c_fnc_call_on_server;
```

set player to have maximum possible rank points
```sqf
[[player], "rank", 99999] call vn_mf_fnc_change_player_stat
```

reset player rank points
```sqf
[[player], "rank", 0] call vn_mf_fnc_change_player_stat
```

change player team
```sqf
[player, "MikeForce"] call vn_mf_fnc_force_team_change
```

----
### ai

Disable AI unit spawning (set AI count to zero, default is 80).
```sqf
para_s_ai_obj_hard_ai_limit = 0;
```

Change the number of enemies that spawn per player (default is 2)
```sqf
para_g_enemiesPerPlayer = 8;
```

spawn a small tracker team to track the player
```sqf
[[player], 1, 1, east] call para_s_fnc_ai_obj_request_pursuit;
```

spawn a big tracker team to track the player -- increases the scaling factor
```sqf
[[player], 10, 1, east] call para_s_fnc_ai_obj_request_pursuit;
```

spawn a small tracker team to track the player where the objective won't die out until the player has killed a lot of AI units -- increases the reinforcements factor
```sqf
[[player], 1, 10, east] call para_s_fnc_ai_obj_request_pursuit;
```

get a count of the number of active AI objectives
```sqf
count para_s_ai_obj_objectives
```

inspect AI objectives as an array of hash maps
```sqf
private _keys = [ 
    "id", 
    "type", 
    "priority", 
    "total_alive_units", 
    "fixed_unit_count", 
    "scaling_factor", 
    "desired_unit_count", 
    "squad_size", 
    "reinforcements_factor", 
    "reinforcements_remaining" 
]; 
 
para_s_ai_obj_objectives apply { 
    private _obj = _x; 
    createHashMapFromArray (_keys apply {[_x, _obj getVariable [_x, objNull]]}); 
}
```

set up an ambush for players
```sqf
/// position of ambush, scaling factor (how many AI at one time), reinforcements (how many AI over time)
[[0, 0, 0], 1, 1] call para_s_fnc_ai_obj_request_ambush
```

change main activation radius for AI objectives (spawn the AI only when players get closer to objectives)
```sqf
para_s_ai_obj_activation_radius = 1000
```

change priority radius for AI objectives (more AI spawn the closer the players get to an objective)
```sqf
para_s_ai_obj_priority_radii = [300,400,500,700,para_s_ai_obj_activation_radius];
```

----
### building

Get more sandbags when testing buildings
```sqf
for "_i" from 0 to 50 do {player addItemToBackpack "vn_prop_fort_mag"}
```

Set a building's build state to 100% (no need to hit it with a shovel)
```sqf
[cursorTarget, 1] call para_s_fnc_building_add_build_progress
```

Set a building's supply level to maximum
```sqf
private _supplySource = cursorTarget getVariable "para_g_current_supply_source";
private _maxCapacity = _supplySource getVariable "para_g_supply_capacity";
_supplySource setVariable ["para_g_current_supplies", _maxCapacity, true];
[cursorTarget, "onSuppliesChanged", [cursorTarget, _maxCapacity]] call para_g_fnc_building_fire_feature_event;
[cursorTarget] call para_s_fnc_building_functional_update;
```

----
### zone tasks

Force completion of current task for a specific zone (i.e. capture/counterattack)
```sqf
// zone names are formatted like this 'zone_ba_ria'
private _zoneName = "INSERT_ZONE_NAME_HERE";
private _task = (mf_s_dir_activeZones get _zoneName) getOrDefault ["currentTask", objNull];
[_task, 'SUCCEEDED'] call vn_mf_fnc_task_complete;
```

Force completion of current task for all active zones (i.e. capture/counterattack)
```sqf
{[_y get "currentTask", 'SUCCEEDED'] call vn_mf_fnc_task_complete} forEach mf_s_dir_activeZones; 
```
----
### DB persistence wipe

force end mission and wipe persistence database (reset whole mission to a fresh state -- useful when testing things related to ranks/zone progression etc)
```sqf
call vn_mf_fnc_end_mission
```

alternatively this can be used to wipe the persistence database, but changes may not reload until you start this mission again
```sqf
["CLEAR"] call para_s_fnc_profile_db;
["SAVE"] call para_s_fnc_profile_db;
```
----
### map markers

see map markers while in the mission, including: site markers; editor blocked areas; zone connectors etc.
```sqf
allMapMarkers apply {_x setMarkerAlpha 1.0};
```

see all non-site markers in the mission
```sqf
allMapMarkers select {
    (_x find "HQ" isEqualTo -1)
    && (_x find "hq" isEqualTo -1)
    && (_x find "AA" isEqualTo -1)
    && (_x find "aa" isEqualTo -1)
    && (_x find "Artillery" isEqualTo -1)
    && (_x find "artillery" isEqualTo -1)
} apply {_x setMarkerAlpha 1.0}
```
----
### sites

get a list of all the background site objects across the whole terrain (these are *not* the objects at the sites, but a special hidden simple object used to track the site's state)
```sqf
missionNamespace getVariable ["sites", []]
```

get a list of all the sites within 100m of the player
```sqf
(missionNamespace getVariable ["sites", []]) select {_x inArea [player, 100, 100, 0, false]}
```

force teardown of a specific site (delete the site)
```sqf
[_hiddenSiteObject] call vn_mf_fnc_sites_teardown_site;
```

force teardown of all the sites within 100m of the player (delete the site)
```sqf
(missionNamespace getVariable ["sites", []])
    select {_x inArea [player, 100, 100, 0, false]}
    apply {[_x] call vn_mf_fnc_sites_teardown_site}
```
----
### vehicle spawn points

get ID numbers of all vehicle spawners waiting in respawn queue
```sqf
vn_mf_spawn_points_to_respawn
```

get ID number of a vehicle spawner point where you are currently looking at the sign for that vehicle spawn point
```sqf
cursorTarget getVariable "veh_asset_spawnPointId"
```

get the last spawned vehicle for a vehicle spawn point
```sqf
private _spawnerID = cursorTarget getVariable "veh_asset_spawnPointId"; 
(vn_mf_veh_asset_spawn_points get _spawnerID) get "lastClassSpawned"
```

get the position of the current vehicle for a vehicle spawn point
```sqf
private _spawnerID = cursorTarget getVariable "veh_asset_spawnPointId"; 
getPosASL ((vn_mf_veh_asset_spawn_points get _spawnerID) get "currentVehicle")
```

delete the current vehicle for a vehicle spawn point to force a respawn
```sqf
private _spawnerID = cursorTarget getVariable "veh_asset_spawnPointId"; 
deleteVehicle ((vn_mf_veh_asset_spawn_points get _spawnerID) get "currentVehicle")
```

get the vehicle spawn point status
```sqf
private _spawnerID = cursorTarget getVariable "veh_asset_spawnPointId"; 
(vn_mf_veh_asset_spawn_points get _spawnerID) get "status"
```

get the available vehicle classes per category for a vehicle spawn point
```sqf
private _spawnerID = cursorTarget getVariable "veh_asset_spawnPointId"; 
createHashMapFromArray (
    (vn_mf_veh_asset_spawn_points get _spawnerID)
    get "settings"
    get "categories"
    apply {
       [_x get "name", _x get "vehicles" apply {_x get "classname"}]
    }
)
```
