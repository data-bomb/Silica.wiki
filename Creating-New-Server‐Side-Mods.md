Creating new server-side mods for Silica servers requires establishing the editor, gathering the necessary references from Cpp2IL, and ensuring the separate build targets (.NET 6.0 for Silica Listen Servers and .NET Standard 2.1 for Silica Dedicated Servers) are accomodated.

***

## Windows Development Environment
1. Install [Visual Studio](https://visualstudio.microsoft.com/)
2. Download the [Mod Template](https://github.com/data-bomb/Silica/raw/main/Silica%20MelonLoader%20Mod.zip)
3. Place the Mod Template in the Visual Studio templates directory (e.g., `%USERPROFILE%\Documents\Visual Studio 2022\Templates\ProjectTemplates`)
4. Create a new Project using the Silica Mod template
5. Gather all references ( see below )
6. Build using the Build Solution option

***

## macOS Development Environment
1. Install [VSCode](https://code.visualstudio.com/docs?dv=osx) or [VSCodium](https://github.com/VSCodium/vscodium/releases)
> [!TIP]
> For VSCodium, click to show all release assets to reveal the .dmg files for macOS
2. Install the [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/sdk-for-vs-code?initial-os=macos)
3. Download the [Mod Template](https://github.com/data-bomb/Silica/raw/main/Silica%20MelonLoader%20Mod.zip)
4. Unzip the Mod Template and open `Si_HelloWorld.cs` in the editor
5. Gather all references ( see below )
6. Build using the Terminal `dotnet build` command

***

## Gather References
1. Clone the [Silica repository](https://github.com/data-bomb/Silica)
2. Copy the `include\` directory from the Silica repository into your local environment at the same level as your new Silica Mod project
```
-repos
--Silica Mod Project 1
--include
```
3. Download [QList.dll](https://github.com/dodad-2/QList/releases) and place it in the `include\` directory
4. Create an `include\net6.0\` directory
5. Download [FixNullableAttribute.dll](https://github.com/data-bomb/FixNullableAttribute/releases) and place it in the `include\net6.0\` directory
6. [Purchase](https://store.steampowered.com/app/1494420/Silica/) and download the Silica game
7. Install MelonLoader: Follow Step 2 through Step 7 of the [Listen Server Setup Instructions](https://github.com/data-bomb/Silica/tree/main?tab=readme-ov-file#listen-server-setup-instructions)
8. Launch Silica and wait for the game to reach the Main Menu then exit
9. Navigate to your Silica game directory and copy the following files into the `include\net6.0\` directory

> [!NOTE]
> For game versions v0.8.122 or later substitute the `Il2CppSilicaCore.dll` file for the `Assembly-CSharp.dll` file.
```
MelonLoader\net6\0Harmony.dll
MelonLoader\net6\Il2CppInterop.Runtime.dll
MelonLoader\Il2CppAssemblies\Assembly-CSharp.dll
MelonLoader\Il2CppAssemblies\Il2Cppcom.rlabrecque.steamworks.net.dll
MelonLoader\Il2CppAssemblies\Il2Cppmscorlib.dll
MelonLoader\Il2CppAssemblies\UnityEngine.CoreModule.dll
MelonLoader\Il2CppAssemblies\UnityEngine.dll
MelonLoader\Il2CppAssemblies\UnityEngine.InputLegacyModule.dll
MelonLoader\Il2CppAssemblies\UnityEngine.PhysicsModule.dll
```
10. Create an `include\netstandard2.1\` directory
11. Download the [Silica Dedicated Server](https://store.steampowered.com/app/2738040/) tool from Steam
12. Install MelonLoader: Follow Step 2 through Step 6 of the [Dedicated Server Setup Instructions](https://github.com/data-bomb/Silica/tree/main?tab=readme-ov-file#dedicated-server-setup-instructions)
13. Download the [launch.bat](https://raw.githubusercontent.com/data-bomb/Silica/main/launch.bat) script and place it into the root of the Silica Dedicated Server directory
14. Double-click `launch.bat` and wait for the server to completely initialize before exiting
15. Navigate to your Silica Dedicated Server directory and copy the following files into the `include\netstandard2.1\` directory

> [!NOTE]
> For game versions v0.8.122 or later substitute the `SilicaCore.dll` file for the `Assembly-CSharp.dll` file.
```
MelonLoader\net35\0Harmony.dll
MelonLoader\net35\MelonLoader.dll
Silica_Data\Managed\com.rlabrecque.steamworks.net.dll
Silica_Data\Managed\Assembly-CSharp.dll
Silica_Data\Managed\UnityEngine.CoreModule.dll
Silica_Data\Managed\UnityEngine.dll
Silica_Data\Managed\UnityEngine.InputLegacyModule.dll
Silica_Data\Managed\UnityEngine.PhysicsModule.dll
```

***

## Loading the Mods

Once you've built a DLL for your mod then place it in the server/game directory's `Mods` sub-directory and then launch the server. Don't forget that you'll also need to add the `Si_AdminMod.dll` (from the [Silica repo's Releases](https://github.com/data-bomb/Silica/releases)) in the `Mods` sub-directory.

***

## Troubleshooting

If you see any red stream across the console when you start the server then this indicates some type of error occurred. Unfortunately, each time a new line is added to the server console it moves the console down to the latest message, so it can be easy to miss these messages. Review the log files to diagnose problems:
```
(Server/Game Directory)\MelonLoader\Latest.log
%USERPROFILE%\Documents\Silica\Server_*.log
```

If you need any further help then stop by the [Silica Modder's Discord server](https://discord.gg/5SHQxFaess).