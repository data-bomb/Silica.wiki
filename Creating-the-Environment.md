

***

## Windows
1. Install [Visual Studio](https://visualstudio.microsoft.com/)
2. Download the [Mod Template](https://github.com/data-bomb/Silica/raw/main/Silica%20MelonLoader%20Mod.zip)
3. Place the Mod Template in the Visual Studio templates directory (e.g., `%USERPROFILE%\Documents\Visual Studio 2022\Templates\ProjectTemplates`)
4. Create a new Project using the Silica Mod template

***

## macOS
1. Install [VSCode](https://code.visualstudio.com/docs?dv=osx) or [VSCodium](https://github.com/VSCodium/vscodium/releases) (Search Release Assets for ".dmg")
2. Install the [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/sdk-for-vs-code?initial-os=macos)
3. Download the [Mod Template](https://github.com/data-bomb/Silica/raw/main/Silica%20MelonLoader%20Mod.zip)
4. Unzip the Mod Template and open `Si_HelloWorld.cs` in the editor

***

## References
1. Clone the [Silica repository](https://github.com/data-bomb/Silica)
2. Copy the `include\` directory from the Silica repository into your local environment at the same level as your new Silica Mod project
```
-repos
--Silica Mod Project 1
--include
```
3. Download [QList.dll](https://github.com/dodad-2/QList/releases) and place it in the `include\` directory
4. Create an `include\net6.0\` directory
5. [Purchase](https://store.steampowered.com/app/1494420/Silica/) and download the Silica game
6. Install MelonLoader: Follow Step 2 through Step 7 of the [Listen Server Setup Instructions](https://github.com/data-bomb/Silica/tree/main?tab=readme-ov-file#listen-server-setup-instructions)
7. Launch Silica and wait for the game to reach the Main Menu then exit
8. Navigate to your Silica game directory and copy the following files into the `include\net6.0\` directory
```
0Harmony.dll
Assembly-CSharp-firstpass.dll
Assembly-CSharp.dll
Il2CppInterop.Runtime.dll
Il2Cppmscorlib.dll
UnityEngine.dll
UnityEngine.CoreModule.dll
UnityEngine.InputLegacyModule.dll
UnityEngine.PhysicsModule.dll
```
9. Create an `include\netstandard2.1\ directory
10. Download the [Silica Dedicated Server](https://store.steampowered.com/app/2738040/) tool from Steam
11. Install MelonLoader: Follow Step 2 through Step 6 of the [Dedicated Server Setup Instructions](https://github.com/data-bomb/Silica/tree/main?tab=readme-ov-file#dedicated-server-setup-instructions)
12. Download the [launch.bat](https://raw.githubusercontent.com/data-bomb/Silica/main/launch.bat) script and place it into the root of the Silica Dedicated Server directory
13. Double-click `launch.bat` and wait for the server to completely initialize before exiting
14. Navigate to your Silica Dedicated Server directory and copy the following files into the `include\netstandard2.1\` directory
```
0Harmony.dll
Assembly-CSharp-firstpass.dll
Assembly-CSharp.dll
MelonLoader.dll
UnityEngine.dll
UnityEngine.CoreModule.dll
UnityEngine.InputLegacyModule.dll
UnityEngine.PhysicsModule.dll
```