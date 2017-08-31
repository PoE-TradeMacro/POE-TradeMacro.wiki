The **Custom Macros** folder in `%USERPROFILE%\Documents\PoE-TradeMacro\` is a place for you to add your own macros/code. It will never be removed/overwritten or modified by TradeMacro. All `.txt`and `.ahk` files in this folder will be appended to TradeMacro after `AdditionalMacros.ahk`.

The file `customMacros_example.txt` not only has some examples and instructions on how to add your own code and reassign previously assigned hotkeys, but also is an important file to actually use yourself. 

### Executing your own code

The reason is a bit technical. AHK has two ways to execute code, the _"normal"_ way by simply writing it down in the script or via function/label call. AdditionalMacros and all custom macros are included in ItemInfo/TradeMacro after at least one `Return` was written in the script. This means that _"normal"_ code execution is not possible anymore. All code after this point has to be executed via label/function call.   
Labels can only be called in two ways. Via hotkey or from inside other labels/functions. This means you either have to add your own hotkeys or add your code inside a label that is being called by TradeMacro/AdditionalMacros. Such a label exists in this example file.

This label is called `CM_ExecuteCustomMacrosCode_Label`:

```autohotkey
; Label gets executed by AdditionalMacros at script start.
CM_MyHotkey:

Return
```

![](http://i.imgur.com/1PffFZm.png)

**Remember**: All code that you want to be executed at script start has to be placed here. 

### Assigning / reassigning hotkeys
		
Every hotkey assigned in AdditionalMacros will be assigned no matter if it's set to _ON_ or _OFF_. It simply won't be triggered if it's off. If you want to use one of those hotkeys for your own macro you have to reassign it via the [_Hotkey command_](https://autohotkey.com/docs/commands/Hotkey.htm). Use the `CM_ExecuteCustomMacrosCode_Label` label in the example file for this.  
Another way would be to edit `AdditionalMacros.txt` and comment the corresponding lines to prevent assigning these hotkeys in the first place, example:

```autohotkey
; This option can be set in the settings menu (ItemInfo tab) to completely disable assigning AdditionalMacros hotkeys.
If (Opts.EnableAdditionalMacros) {
	Hotkey, % AM_TogglePOEItemScript[2]	, AM_TogglePOEItemScript_HKey	, % AM_TogglePOEItemScript[1]
	Hotkey, % AM_Minimize[2]		, AM_Minimize_HKey		, % AM_Minimize[1]
	Hotkey, % AM_HighlightItems[2]		, AM_HighlightItems_HKey	, % AM_HighlightItems[1]
	Hotkey, % AM_HighlightItemsAlt[2]	, AM_HighlightItemsAlt_HKey	, % AM_HighlightItemsAlt[1]
	;Hotkey, % AM_LookUpAffixes[2]		, AM_LookUpAffixes_HKey		, % AM_LookUpAffixes[1]
	Hotkey, % AM_CloseScripts[2]		, AM_CloseScripts_HKey		, % AM_CloseScripts[1]
	Hotkey, % AM_KickYourself[2]		, AM_KickYourself_HKey		, % AM_KickYourself[1]
	Hotkey, % AM_Hideout[2]			, AM_Hideout_HKey		, % AM_Hideout[1]
	Hotkey, % AM_ScrollTabRight[2]		, AM_ScrollTabRight_HKey	, % AM_ScrollTabRight[1]
	Hotkey, % AM_ScrollTabLeft[2]		, AM_ScrollTabLeft_HKey		, % AM_ScrollTabLeft[1]
	;Hotkey, % AM_ScrollTabRight[3]		, AM_ScrollTabRightAlt_HKey	, % AM_ScrollTabRight[1]
	Hotkey, % AM_ScrollTabLeft[3]		, AM_ScrollTabLeftAlt_HKey	, % AM_ScrollTabLeft[1]
	Hotkey, % AM_SendCtrlC[2]		, AM_SendCtrlC_HKey		, % AM_SendCtrlC[1]
	Hotkey, % AM_Remaining[2]		, AM_Remaining_HKey		, % AM_Remaining[1]
	Hotkey, % AM_JoinGlobal820[2]		, AM_JoinGlobal820_HKey		, % AM_JoinGlobal820[1]
	Hotkey, % AM_SetAfkMessage[2]		, AM_SetAfkMessage_HKey		, % AM_SetAfkMessage[1]
	Hotkey, % AM_AdvancedItemInfo[2]	, AM_AdvancedItemInfo_HKey	, % AM_AdvancedItemInfo[1]
	Hotkey, % AM_WhoisLastWhisper[2]	, AM_WhoisLastWhisper_HKey	, % AM_WhoisLastWhisper[1]
}
```

![](http://i.imgur.com/t8MB6DT.png)

### Examples

#### Declaring a global variable for further use in your macros

To avoid any conflicts with global variables defined elsewhere it is suggested to prefix your variable, for example `cm`.

```autohotkey
CM_ExecuteCustomMacrosCode_Label:
	global cmMyVar1 := false
	global cmMyVar2 := "false"
Return
```

![](http://i.imgur.com/9m1o4ui.png)

#### Reassigning the _F4_ hotkey that is already assigned in AdditionalMacros

_F4_ is already being used in the script but you want to use it for something else.

```autohotkey
CM_ExecuteCustomMacrosCode_Label:
	Hotkey, F4, CM_MyHotkey_Label
Return

CM_MyHotkey_Label:
	SendInput {Ctrl Down}{Enter}{Ctrl Up}Thx, have a nice day.{Enter}	
Return
```

![](http://i.imgur.com/jXfLI90.png)

#### Hotkey, created without the _Hotkey_ command

Overwriting previously assigned hotkeys is not possible this way, resulting in a _"duplicate key"_ error.

```autohotkey
CM_ExecuteCustomMacrosCode_Label:

Return

F2::SendInput {Ctrl Down}{Enter}{Ctrl Up}Thx, have a nice day.{Enter}
```

![](http://i.imgur.com/PtZkgWX.png)
                                
---------------------------
																				  
AutoHotkey IDE's and Editor setups (NotePad++, Sublime, Vim):                                                                     
https://github.com/ahkscript/awesome-AutoHotkey#integrated-development-environment   
																				  
Curated list of awesome AHK libs, lib distributions, scripts, tools and resources:    
https://github.com/ahkscript/awesome-AutoHotkey        