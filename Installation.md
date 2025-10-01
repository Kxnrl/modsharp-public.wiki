在开始之前，我们会做如下定义：
- CS2服务端目录：`{CS2}`

1. 修改`gameinfo.gi`

请前往`{CS2}/game/csgo/gameinfo.gi`，做出如下修改：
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
> 此处操作和你安装Metamod是一样的，只不过这里的路径由 `csgo/addons/metamod` 换成 `sharp`

2. 将sharp包放置在`{CS2}/game`目录下。
> [!NOTE]
> 示例结构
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

3. 启动服务器。
