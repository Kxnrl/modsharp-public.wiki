Before we begin, we will make the following definitions:
- CS2 Server Directory: `{CS2}`

1. Check Environment

Common Dependencies:
- .NET 9

If you are a Windows user, please ensure you have installed the following:
- Visual Studio Redistributable

> [!NOTE]
> - If you are missing Visual Studio Redistributable, you can download it here: [Download Link](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)
> - If you are missing .NET 9, download it here: [Download Link](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)

If you are a Linux user

If your runtime environment is Docker, please use the Steam RT3 image (refer to: registry.gitlab.steamos.cloud/steamrt/sniper/sdk:latest)
> [!NOTE]
> Many Linux users are now using Pterodactyl Panel, you can refer to: https://github.com/1zc/CS2-Pterodactyl

Please refer to the [.NET download page](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) to install .NET 9 in the image, which will not be detailed here.

If you are not using Docker, please [install SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD) yourself and download Steam RT3.
> [!NOTE]
> Example Steam RT3 installation tutorial: 
> After you start SteamCMD, run the following commands in sequence:
> - force_install_dir ~/steamrt
> - login anonymous
> - app_update 1628350 validate

> [!NOTE]
> Please note that due to SteamRT3 limitations, we cannot use the system's .NET.
> Please download the .NET release package according to the [.NET download page](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) provided above and extract it to `{CS2}/game/sharp/runtime`.

2. Modify `gameinfo.gi`

Please go to `{CS2}/game/csgo/gameinfo.gi` and make the following changes:
```diff
    // ...Ignore
	FileSystem
	{
		SearchPaths
		{
			Game_LowViolence	csgo_lv // Perfect World content override

+			Game	sharp

			Game	csgo
			Game	csgo_imported
			Game	csgo_core
			Game	core

			Mod		csgo
			Mod		csgo_imported
			Mod		csgo_core

			AddonRoot			csgo_addons
			OfficialAddonRoot	csgo_community_addons

			LayeredGameRoot		"../game_otherplatforms/etc" [$MOBILE || $ETC_TEXTURES] //Some platforms do not support DXT compression. ETC is a well-supported alternative.
			LayeredGameRoot		"../game_otherplatforms/low_bitrate" [$MOBILE]
		}

		"UserSettingsPathID"	"USRLOCAL"
		"UserSettingsFileEx"	"cs2_"
	}

    // ...Ignore
```
> [!NOTE]
> This operation is the same as installing Metamod, except the path is changed from `csgo/addons/metamod` to `sharp`

3. Place the sharp package in the `{CS2}/game` directory.
> [!NOTE]
> Example structure:
> ```
> .
> ├── bin
> ├── core 
> ├── cs2.sh
> ├── csgo
> ├── csgo_community_addons
> ├── csgo_core 
> ├── csgo_imported 
> ├── csgo_lv
> ├── sharp
> └── thirdpartylegalnotices.txt
> ```

4. Start the server.
