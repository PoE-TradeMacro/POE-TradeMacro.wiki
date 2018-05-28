
1. Install AHK (http://ahkscript.org)
2. Download the [latest release](https://github.com/POE-TradeMacro/POE-TradeMacro/releases/latest) and extract the zip-file. 
3. Make sure to run PoE in (borderless) windowed mode. Otherwise it won't work!
4. Run **Run_TradeMacro.ahk**.
5. Default league is set to `tmpstandard` (Softcore Temp-League).
6. A lot of options, including the league can be changed by opening the settings window or editing `config_trade.ini`.   

> **Right-click the script icon in your system tray and select `PoE Item Info Settings` to open the settings window and to edit both `PoE-ItemInfos` and `PoE-TradeMacros` settings.**

#### Shortcuts ####

|Shortcut|Description|
|---	|---	|
| `ctrl + c`      | See item info (via PoE-ItemInfo). 
| `ctrl + d`      | Search item on poe.trade.
| `ctrl + alt + d`  | Advanced item search (select mods). 
| `ctrl + i`      | Opens a text input where you can type an item name to search for.
| `ctrl + w`      | Open the items wiki page. 
| `ctrl + q`      | Open the item search on poe.trade instead of showing a tooltip with results.
| `ctrl + shift + d`  | Open an item on poeapp.com.
| `ctrl + e`      | Show item age (own listed items if account name is specified in settings).
| `ctrl + l`      | Switch leagues.
| `ctrl + r`      | Copies an item note for premium tabs to your clipboard that creates a valid currency ratio on all trade sites.


#### Additional Macros ####

`AdditionalMacros.txt` allows you to add your own macros to be included in the script or to use some of the already created macros. Simply remove the comment by deleting the `;` in front of a line.

You can edit/open this file by right clicking the TradeMacro system tray icon and selecting `open -> AdditionalMacros.txt`

#### Commandline arguments ####

TradeMacro supports passing arguments to the run script. There are multiple ways to do this:
- By making a windows shortcut to `Run_TradeMacro.ahk`, right-clicking it, editing it's target field and adding for example `-noelevation` at the end.  
![](http://i.imgur.com/THGSE1U.jpg)
- By starting `Run_TradeMacro.ahk` via a batch script (or whatever language you want), for example:
```batch
cd /D "C:\Full\Path\To\Script\PoE-TradeMacro" 
start Run_TradeMacro.ahk -noelevation
```

|Argument|Description|
|---	|---	|
| -noelevation | Skips elevating the script to use admin rights (not recommended). |
| -nosplash | Skips the splash texts shown while starting the script.|