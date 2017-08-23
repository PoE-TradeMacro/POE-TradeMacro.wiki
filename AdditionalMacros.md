### Hotkey/macro descriptions

| Hotkey/function name | Description |
|-----|-----|
| TogglePOEItemScript | Winkey+D minimizes the active PoE window (PoE stays minimized this way). |
| Minimize			| Ctrl+F fills search bars in the stash or vendor screens with the item's name or info you're hovering over.<br>Function parameters, change if needed or wanted:<br><ol><li>Use broader search terms, default = false. </li><li>Leave the search field after pasting the search terms, default = true.</li></ol> |
| HighlightItems	|  |
| HighlightItemsAlt	|  |
| LookUpAffixes		|  |
| CloseScripts		|  |
| KickYourself		|  |
| Hideout			|  |
| ScrollTabRight	|  |
| ScrollTabLeft		|  |
| SendCtrlC			|  |
| Remaining			|  |
| Join820			|  |
| SetAfkMessage		|  |
| AdvancedItemInfo	|  |

### Editing the script

Use the global variables to enable/disable hotkeys and set a key combination.        
																				  
You can also add your own macros here, but adding your own files in the subfolder `CustomMacros\` is the more preferable solution. All files there will be appended.   
Please make sure that any issues that you are experiencing aren't related to your own macros before reporting them.                                                        
For example, paste the line `^Space::SendInput {Enter}/oos{Enter}` in an `.ahk` file, place it in the CustomMacros folder and you have your macro ready. It's that easy.                                 
																				  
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