This sets up a local/personal mission build so that
1. You can edit the mission in the editor
2. You can change config settings outside the 'server parameter' options menu

You can then create a PBO from whatever you do with this personal build and load that PBO onto server(s).

These won't be up to date with latest changes on the GitHub repository. And you will have to manually update your version with any changes Savage Game Design include in later Mike Force releases.

---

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

----

Old instructions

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

