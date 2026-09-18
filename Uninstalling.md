This guide is only for if you want to uninstall and **stop using the app**. If you just need to update, read either **[Installation: Windows](https://github.com/ClarionCorp/app/wiki/Installation:-Windows)** or **[Installation: Linux](https://github.com/ClarionCorp/app/wiki/Installation:-Linux)**.

# Uninstalling UE4SS
First, we need to remove UE4SS from the game. Just deleting the App will not stop the modloader from running.

### From the App
In the Settings menu, at the bottom, there is a section called "Danger Zone". If you click `Uninstall UE4SS`, it will remove all files associated with UE4SS from your game folder. Please close OS before running this to ensure it goes smoothly.

### From the Files
In case you already got rid of the app or uninstalled it, you can manually remove the files from the Game Directory yourself. Open the game's installation directory and open `OmegaStrikers/Binaries/Win64`. In this folder, delete the following files/folders:
- Mods/
- UE4SS.dll
- dwmapi.dll
- UE4SS-settings.ini
- Changelog.md
- README.md

# Uninstalling the App
For installed versions, you can just use your operating system's uninstaller. On Windows, search "Add or Remove Programs" in Search, and look for "Ai.Mi App" in the list.

For portable versions, just delete the executable or AppImage.

If you want to also clean up the app's database/cache/etc. files, you can find that folder here:
- Windows: `C:\Users\<user>\AppData\Roaming\com.blals.aimiapp\`
- Linux: `~/.local/com.blals.aimiapp`