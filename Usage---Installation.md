
1. Install AHK (http://ahkscript.org)
2. Download the [latest release](https://github.com/POE-TradeMacro/POE-TradeMacro/releases/latest) and extract the zip-file. 
3. Make sure to run PoE in (borderless) windowed mode. Otherwise it won't work!
4. Run **_Run_Only_This.ahk_** or (`Run_without_Admin_Elevation.ahk` if you don't need and want it). As of [2.0.0-beta](https://github.com/PoE-TradeMacro/POE-TradeMacro/releases/tag/2.0.0-beta) please use **_Run_TradeMacro.ahk_** .
5. Default league is set to `tmpstandard` (Softcore Temp-League).
6. A lot of options, including the league can be changed by opening the settings window or editing `config_trade.ini`.   

> **Right-click the script icon in your system tray and select `PoE Item Info Settings` to open the settings window and to edit both `PoE-ItemInfos` and `PoE-TradeMacros` settings.**

####Shortcuts####

|Shortcut|Description|
|---	|---	|
| ctrl+c      | See item info (via PoE-ItemInfo). 
| ctrl+d      | Search item on poe.trade.
| ctrl+alt+d  | Advanced item search (select mods). 
| ctrl+i      | Opens a text input where you can type an item name to search for.
| ctrl+w      | Open the items wiki page. 
| ctrl+q      | Open the item search on poe.trade instead of showing a tooltip with results.
| ctrl+e      | Show item age (own listed items if account name is specified in settings).
| ctrl+l      | Switch leagues.

####Additional Macros####

`AdditionalMacros.txt` allows you to add your own macros to be included in the script or to use some of the already created macros. Simply remove the comment by deleting the `;` in front of a line.

You can edit/open this file by right clicking the TradeMacro system tray icon and selecting `open -> AdditionalMacros.txt`