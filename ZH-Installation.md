在开始之前，我们会做如下定义：
- CS2服务端目录：`{CS2}`

1. 检查环境

通用依赖：
- .NET 9

如果你是Windows用户，请确保你已经安装了如下内容：
- Visual Studio Redistributable

> [!NOTE]
> - 如果你缺少Visual Studio Redistributable，你可以前往此处下载：[下载链接](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist?view=msvc-170)
> - 如果你缺少.NET 9，前往此处下载：[下载链接](https://dotnet.microsoft.com/zh-cn/download/dotnet/9.0)

如果你是Linux用户

如你的运行环境是Docker，请使用Steam RT3镜像（参阅：registry.gitlab.steamos.cloud/steamrt/sniper/sdk:latest）
> [!NOTE]
> 现在Linux用户应该有不少人用的是翼龙面板，你可以参阅：https://github.com/1zc/CS2-Pterodactyl

请参阅[.NET下载页面](https://dotnet.microsoft.com/zh-cn/download/dotnet/9.0)在镜像中安装.NET 9，此处不再赘述。

如果你没有使用Docker，请自行[安装SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)，并下载Steam RT3。
> [!NOTE]
> 示例Steam RT3安装教程：当你启动SteamCMD以后，依次运行如下指令
> - force_install_dir ~/steamrt
> - login anonymous
> - app_update 1628350 validate

> [!NOTE]
> 请注意，由于SteamRT3的限制，我们没办法使用系统的.NET。
> 请自行根据上文提供的[.NET下载页面](https://dotnet.microsoft.com/zh-cn/download/dotnet/9.0)下载.NET的发行包，并将其解压至`{CS2}/game/sharp/runtime`中。

2. 修改`gameinfo.gi`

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

3. 将sharp包放置在`{CS2}/game`目录下。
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

4. 启动服务器。
