####1. My shortcuts aren't working (except ctrl + c maybe), what's wrong? Panic! ####

> You're probably executing/starting the wrong file. The only file to use is `Run.ahk` in the root directory. Nothing else.  
> You can also try running it as administrator, this should be always the case though.

#### 2. Do I have to edit the .ini file to change settings? #####

> No, you can right-click the scripts icon in your system tray and select "PoE Item Info Settings" to edit both PoE-ItemInfos and PoE-TradeMacros settings.

#### 3. Can this script price `rare` items? ####

> Not yet. Regarding normal/magic/rare items: So far it only considers the item name and type (amulet for example) but ignores the name if the item has more important properties:
> - 5l/6l
> - (planned) item level is of highest item level needed for crafting
> - (planned) item sub type if it's a desired crafting base

#### 4. Can't you just use the advanced search for uniques on rare items, too? ####

> In theory, probably. Needs more work/time to implement though. No ETA on this. Help is always appreciated.

#### 5. How does searching `uniques` work? ####

> `Ctrl + d`: Item name sockets and links (if 5l/6l) are used. Corrupted items are being ignored unless yours is corrupted, too. We also take the item levels needed to 5s/6s an item into consideration. For example excluding items below iLvl 50 if yours is 50+ on item Body Armour and 2h bases. 

> `Ctrl + alt + d`: In addition you can select the items mods which can have variable rolls and set their min-/max-values.

#### 6. How does searching `gems` work? ####

> - If your gem is corrupted, so are all results, if your's is not, so aren't the results.
> - If the gem level is 16 or higher, the level is included as min-level. This can be customized by changing the `GemLevel` setting.
> - If your gem has quality it is inluded as min-quality and max-quality (exact match). This can be changed to a range (`min-quality = gemQuality - x` and `max-quality = gemQuality + x`) by editing the `GemQualityRange` setting.   