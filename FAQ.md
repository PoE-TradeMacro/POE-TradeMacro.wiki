####1. My shortcuts aren't working (except ctrl + c maybe), what's wrong? Panic! ####

> You're probably executing/starting the wrong file. The only file to use is `Run.ahk` in the root directory. Nothing else.

#### 2. Do I have to edit the .ini file to change settings? #####

> No, you can right-click the scripts icon in your system tray and select "PoE Item Info Settings" to edit both PoE-ItemInfos and PoE-TradeMacros settings.

#### 3. Can this script price rare items? ####

> Not yet. Regarding normal/magic/rare items: So far it only considers the item name and type (amulet for example) but ignores the name if the item has more important properties:
> - 5l/6l
> - (planned) item level is of highest item level needed for crafting
> - (planned) item sub type if it's a desired crafting base

#### 4. Can't you just use the advanced search for uniques on rare items, too? ####

> In theory, probably. Needs more work/time to implement though. No ETA on this. Help is always appreciated.

#### 5. How does searching uniques work? ####

> `Ctrl + d`: Item name and item level ([planned] if over 50), sockets/links (if 5l/6l) are used. 
> `Ctrl + shift + d`: In addition you can select the items mods which can have variable rolls and set their min-/max-values.