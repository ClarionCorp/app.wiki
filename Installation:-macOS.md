> [!Warning]
> All public builds will only be downloadable from GitHub or ClarionCorp.net. Downloading from any other source cannot be trusted without checking its hash. If you don't know what that means, trash it and download it from one of those two sources instead.
>
> (Bleeding Edge previews can only be found in the CC Discord under `#bleeding-edge`)

# Setting up CrossOver
When installing Omega Strikers on CrossOver, please make sure your Bottle is called "Omega Strikers" and installed in the default location (`~/Library/Application Support/CrossOver`). Otherwise, the App will fail to pick up on your game.

Once OS is installed, we'll need to add an override DLL. Click on your Bottle, then on the sidebar click on `Wine Configuration`. In the popup, click the `Libraries` tab. Then, under `New override for library:`, type in `dwmapi` and click **Add**. Then click **OK** to close that window.


# App Setup
Next, visit the [Releases](https://github.com/ClarionCorp/app/releases/latest) page, then scroll down and expand **Assets** if it isn't already. Download the `.dmg` file, then open it. It should prompt you to place the AiMiApp in your Applications folder.

If it says "AiMiApp is damaged and cannot be opened", run the command below in your terminal. It gives this error because the app is not signed because that costs me $100/yr. Sorry.

```sh
xattr -c /Applications/AiMiApp.app
```

Once open, if prompted, you'll want to select `OmegaStrikers.exe` in:
```
~/Library/Application Support/CrossOver/Bottles/Omega Strikers/drive_c/Program Files (x86)/Steam/steamapps/common/OmegaStrikers
```
Then you should be good to go!

# Updating
Whenever an update is available, the app will let you know and redirect you to GitHub for it. Just remove the previous app in the Applications folder and drop in the new one. Your database file will be automatically migrated to the new version when launched.