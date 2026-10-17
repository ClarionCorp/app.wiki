# App Logs
You can view/copy all current log files from the Help Menu (bottom right or F6). If you want the actual files or any previous ones, they can be found in `C:\Users\USERNAME\AppData\Roaming\com.blals.aimiapp\logs`. You can get there immediately from the Run dialog (WIN + R) by typing `%appdata%\com.blals.aimiapp\logs`, and pressing ENTER.

# Mod Logs
These aren't very helpful after I had to remove most logging, but they can be found (with no history) in `<OS Game Install Directory>\OmegaStrikers\Binaries\Win64\UE4SS.log`.

# Crash Dumps
If your game unexpectedly closes or crashes, check `<OS Game Install Directory>\OmegaStrikers\Binaries\Win64\` for a `.dmp` file from today's date. If there is one, let me know and we'll work out a way to send it to me. These are extremely helpful. Also grab the latest **App** and **Game** logs if you can.

# Game Logs
This is the log file reported by the game, and it could be useful in crash reports. This can be found in `C:\Users\USERNAME\AppData\Local\OmegaStrikers\Saved\Logs\OmegaStrikers.log` or `%localappdata%\OmegaStrikers\Saved\Logs\OmegaStrikers.log` from the run dialog.

# Mod JSON Files
These are what get updated in realtime whenever a hook fires in game or players get updated. They can be found in `C:\Users\USERNAME\AppData\Local\Temp\AiMiApp` or `%localappdata%\Temp\AiMiApp` from the run dialog.