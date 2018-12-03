### Hotkey/macro descriptions

| Hotkey / function name | Description |
|-----|-----|
| TogglePOEItemScript | Pause item parsing with the `pause` key (other macros remain). |
| Minimize			| `Winkey+D` minimizes the active PoE window (PoE stays minimized this way). |
| HighlightItems	| `Ctrl+F` fills search bars in the stash or vendor screens with the item's name or info you're hovering over.<br>Function parameters, change if needed or wanted:<br><ol><li>Use broader search terms, default = false. </li><li>Leave the search field after pasting the search terms, default = true.</li></ol> |
| HighlightItemsAlt	| `Ctrl+Alt+F` uses much broader search terms for the highlight function. |
| LookUpAffixes		| `Ctrl+M` opens poeaffix.net in your browser, navigating to the item that you're hovering over. |
| CloseScripts		| `Ctrl+Esc` closes all running scripts specified by (and including) ItemInfo or TradeMacro. |
| KickYourself		| `F4` to quickly leave a group by kicking yourself. Only works for one specific character name, which you have to edit in. |
| Hideout			| Go to hideout with `F5`. |
| ScrollTabRight	| `Ctrl+scroll down` scrolls through stash tabs rightward. |
| ScrollTabLeft		| `Ctrl+scroll up` scrolls through stash tabs leftward. |
| ScrollTabRightAlt	| `Holding right mouse button+scroll down` scrolls through stash tabs rightward |
| ScrollTabLeftAlt	| `Holding right mouse button+scroll up` scrolls through stash tabs leftward. |
| SendCtrlC			| `Ctrl+right mouse button` sends ctrl+c. |
| Remaining			| Mobs remaining with `F9`. |
| SetAfkMessage		| `F11` to paste a predefined afk message to your chat and mark "X" so you can type in the estimated time. |
| AdvItemFilterPreview	| `Ctrl+alt+c` Parses your current loot filter (if a custom filter is being used) and shows a highlighting preview for your item, including information about the matching filter rule  |
| WhoisLastWhisper	| `Ctrl+alt+enter` to uss the "/whois" chat command on the last person who whispered. |
| JoinChannel		| Join a channel with `F10`, you can edit which one. |
| OpenOnPoEAntiquary	| Use `ctrl+alt+a` to open an item on http://poe-antiquary.xyz to lookup a price history from last leagues. |

### How does the script work / Editing the script

The Additional Macros script shouldn't be edited.

To add your own macros, use the subfolder `CustomMacros\`. All files there will be appended.   
Please make sure that any issues that you are experiencing aren't related to your own macros before reporting them.                                                        
For example, paste the line `^Space::SendInput {Enter}/oos{Enter}` in an `.ahk` file, place it in the CustomMacros folder and you have your macro ready. It's that easy.

[Detailed guide to Custom Macros](https://github.com/PoE-TradeMacro/POE-TradeMacro/wiki/Custom-Macros)
																				  
- Hotkeys you can use: https://autohotkey.com/docs/KeyList.htm.                        
- Autohotkey Quick Reference: https://autohotkey.com/docs/AutoHotkey.htm.              
- Using a hotkey in your custom macro that is assigned in this scrip but set to `off` won't work since that hotkey exists but is disabled. Use the hotkey command to overwrite and enable it: https://autohotkey.com/docs/commands/Hotkey.htm.            
																				  
Declaring variables or executing code outside of functions, labels or hotkeys won't work in AdditionalMacros or your custom macros. Read more about it here:             
https://autohotkey.com/docs/Scripts.htm#auto (script auto-execute section).          
Function calls via hotkeys work though.                                              
																				  
AutoHotkey IDE's and Editor setups (NotePad++, Sublime, Vim):                                                                     
https://github.com/ahkscript/awesome-AutoHotkey#integrated-development-environment   
																				  
Curated list of awesome AHK libs, lib distributions, scripts, tools and resources:    
https://github.com/ahkscript/awesome-AutoHotkey                                      