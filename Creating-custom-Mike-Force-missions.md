# Initial Setup 

The Mike Force workshop scenarios are not editable. To be able to create your own Mike Force variants you will need to follow one of the sets of instructions outlined here.

- [GitHub Desktop](#github-desktop)
- [PBO Unpacking](#pbo-unpacking)
- [No_PBO zip file](#no_pbo-zip-file)

## GitHub Desktop

This sets up your local/personal mission build so that
1. You can edit the mission in the editor
2. You can change config settings outside the 'server parameter' options menu
3. You can always pull the latest changes from Savage Game Design repositories (git pull)

While there are a lot of steps, **you should only need to do this process ONCE**. 

Once it's done, you're set up for good.

You can then create a PBO from whatever you do with this personal build and load that PBO onto server(s).

---

0. Create a folder called `MIKE-FORCE` in your Documents folder.
1. Create 2x more folders in the `MIKE-FORCE` folder. One called `MikeForce` and another called `Paradigm`

![image](https://github.com/user-attachments/assets/f6c7ffa6-6a53-41a7-9206-bebbf671522a)


2. Download and start github desktop https://desktop.github.com/download/
3. Set up Mike Force via GitHub Desktop
  - Clone Mike Force -- top left of window menu in GitHub Desktop. `File > Clone Repository`.
  - Click on URL option in the pop up menu
  - Paste https://github.com/Savage-Game-Design/Mike-Force into the repository URL field
  - Set the local path to your `MikeForce` folder (the one in the `MIKE-FORCE` folder)

![image](https://github.com/user-attachments/assets/024a34d3-09ef-4b44-8311-02d2e652b51b)


4. Repeat 3 for Paradigm with URL https://github.com/Savage-Game-Design/Paradigm and the `Paradigm` folder.
5. Open the `MikeForce` folder in file explorer
6. Copy the `user_paths_example.py` file, paste it in the same folder, rename the new file to `user_paths.py`

![image](https://github.com/user-attachments/assets/6e4bc4b7-2124-45d5-aba8-05f164598f0d)


7. Open the `user_paths.py` file in Notepad or Notepad++ etc. Leave it open for now.
8. Back in windows explorer, go to the `Paradigm` folder, then copy the address from the address bar. See the blue highlighted text in the picture below.

![image](https://github.com/user-attachments/assets/c8f22fb3-9f8f-4e6b-a2d4-1ff9e0dc9ceb)


9. Back in `user_paths.py` in notepad, highlight exactly what is highlighted in the screenshot below. Paste the address of Paradigm.

![image](https://github.com/user-attachments/assets/29385fc3-791d-4ecb-8ff3-cabfcb16c17f)
![image](https://github.com/user-attachments/assets/9b8f065d-bfa7-4790-ae02-7a046acb5411)


10. Repeat steps 8 and 9, but for you Arma3 MP Mission folder.

![image](https://github.com/user-attachments/assets/67701926-3ec8-4adb-b925-5a9390f1db69)
![image](https://github.com/user-attachments/assets/7ac6519b-16c2-4ad2-b2fb-2ebae3e2bba7)


11. Save the `user_paths.py` file in notepad.
12. Install Python 3.10 from the microsoft store. It needs to be 3.10. (Official python from python website never worked for me). https://www.microsoft.com/store/productId/9PJPW5LDXLZ5?ocid=pdpshare
13. Press windows key. Type `CMD` then click on `Run As Administrator` in the right hand side of the start menu. Click Yes to the pop up asking about being able to make changes

![image](https://github.com/user-attachments/assets/b8cc03c4-bf23-4984-ad08-93c47d18798f)


14. In Windows Explorer again, copy the address path of your `MikeForce` folder

![image](https://github.com/user-attachments/assets/722aae5c-f842-4375-838b-53c919a86623)

15. Back in Command prompt, type `cd `  including the space. Then press `SHIFT + INSERT`. Should look like this now `cd C:\Users\dijksterhuis\Documents\MIKE-FORCE-SETUP-DEMO\MikeForce`
16. Press Enter

![image](https://github.com/user-attachments/assets/b59ab1e8-705e-487a-a228-33b9614ced8f)

17. Type `python3 setup_dev_environment.py`
18. Press Enter.

![image](https://github.com/user-attachments/assets/eccd674e-e3ec-4cf7-b7aa-b34a94402b57)

19. All being well, you should see output like the screenshot above
20. In your MP Missions folder, you should now see these mission folders

![image](https://github.com/user-attachments/assets/843ef940-cbf0-484e-903b-082609a73b94)

21. In the Arma3 host mission / mission select you should now see a green mission. you can edit this in the editor by click the button on the bottom right of the screen now.

## Other options (not GitHub Desktop)

These set up a local/personal mission build so that
1. You can edit the mission in the editor
2. You can change config settings outside the 'server parameter' options menu

You can then create a PBO from whatever you do with this personal build and load that PBO onto server(s).

These won't be up to date with latest changes on the GitHub repository. And you will have to manually update your version with any changes Savage Game Design include in later Mike Force releases.

### PBO unpacking

You can unpack the PBO as explained by @spoffy here https://discord.com/channels/824223048940519434/840578393178767370/999301380563013725

> If you want to use only the vanilla Arma tools, you can extract PBOs using: https://community.bistudio.com/wiki/BankRev
> 
> Which you can find at (for example):
> `F:\Steam\steamapps\common\Arma 3 Tools\FileBank`
> 
> Although I'd definitely recommend PBO Manager, it's what I use for packing and unpacking missions (mods are a whole other ballgame).
> 
> The file you'll want to edit to make any parameter changes persistent is: mission\config\params.hpp.
> You need to find the parameter you want to change, and set default to one of the things listed next to values 
> 
> So typically you'd:
> - Unpack the .pbo with PBO Manager or BankRev
> - Edit the params.hpp
> - Repack the .pbo with PBO  Manager or Arma 3 tools
> 
> You can get the most recent PBO releases here https://github.com/Savage-Game-Design/Mike-Force/releases

#### DJ's updated instructions

1. Download [pboman3](https://github.com/winseros/pboman3/releases) (the installer zipfile)
2. Install pboman3
3. Subscribe to `Mike Force [MAP VARIANT]` on steam (make sure steam downloads the workshop content before doing step 4)
  - Cam Lao Nam: https://steamcommunity.com/sharedfiles/filedetails/?id=2477873447
  - Khe Sahn: https://steamcommunity.com/sharedfiles/filedetails/?id=2611728350
  - The Bra: https://steamcommunity.com/sharedfiles/filedetails/?id=2834254797
  - Altis: https://steamcommunity.com/sharedfiles/filedetails/?id=2834253540
4. Find the appropriate folder for the workshop content in your steam library... the last 10 digit number should always be the same (the scenario's steam ID)
  - Cam Lao Nam: `SteamLibrary\steamapps\workshop\content\107410\2477873447`
  - Khe Sahn: `SteamLibrary\steamapps\workshop\content\107410\2611728350`
  - The Bra: `SteamLibrary\steamapps\workshop\content\107410\2834254797`
  - Altis: `SteamLibrary\steamapps\workshop\content\107410\2834253540`
5. Copy the `LONGBUNCHOFNUMBERS_legacy.bin` file to your `Documents\Arma 3\MPMissions` folder
6. Rename the file to `vn_mf_latest.map_name_goes_here.pbo`. mak sure the map name is all lowercase. make sure you actually change the file extension too. example for Cam Lao Nam: `vn_mf_latest.cam_lao_nam.pbo`
7. Right click on the pbo file, highlight the PBO Manager context menu then select the `Unpack as "vn_mf_latest.map_name_goes_here"` option
8. This will create a new folder in your MPMissions called `vn_mf_latest.map_name_goes_here` which should contain all the files

Note -- for the 1.00.3 release there's two blank/empty files that need to be added manually (both of them are just empty files which is why they don't exist in the output)
- `description.inc`
- `config\subconfigs\tasks\support\acav\tasks.hpp`


### No_PBO zip file

The v1.00.03 GitHub release assets include a `mike_force_v01_00_03_missions_no_pbo.zip` file which you should be able to download, extract the folders (right click, Extract All), then just copy the extracted folders directly into your Arma3 MP Missions folder.

https://github.com/Savage-Game-Design/Mike-Force/releases/download/v1.00.03/mike_force_v01_00_03_missions_no_pbo.zip

![image](https://github.com/user-attachments/assets/1a160883-9121-4628-82d9-33df6288f43b)

# Important EDEN Editor Mission Assets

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

Players leave a lot of junk laying on the ground when trying on various kits and gear. Trash cans delete all `GroundWeaponHolder` within a 20 metre radius.

To make trash cans functional there must be a related `Arsenal` map marker nearby (the variable name must start with `arsenal`)
![image](https://github.com/user-attachments/assets/e72e9aa6-0415-42ba-8d3a-f86344c54012)

The trashcan object itself must have a variable name following the pattern `arsenal_cleanup_N` where `N` is a number (`N` must not be greater than the number of arsenals -- can only have one trash can per arsenal).