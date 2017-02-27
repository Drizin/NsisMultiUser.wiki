# Standard Callbacks

Like all other regular NSIS pages, both the MULTIUSER_PAGE_INSTALLMODE and MULTIUSER_UNPAGE_INSTALLMODE pages support the standart PRE, SHOW, LEAVE callbacks (you can use the same code also when not using any of the `MUI` libraries):

```nsis
!define MUI_PAGE_CUSTOMFUNCTION_PRE PageInstallModePre
!define MUI_PAGE_CUSTOMFUNCTION_SHOW PageInstallModeShow
!define MUI_PAGE_CUSTOMFUNCTION_LEAVE PageInstallModeLeave
!insertmacro MULTIUSER_PAGE_INSTALLMODE
...
!define MUI_PAGE_CUSTOMFUNCTION_PRE un.PageInstallModePre
!define MUI_PAGE_CUSTOMFUNCTION_SHOW un.PageInstallModeShow
!define MUI_PAGE_CUSTOMFUNCTION_LEAVE un.PageInstallModeLeave
!insertmacro MULTIUSER_UNPAGE_INSTALLMODE
```

# NsisMultiUser Callbacks

### `MULTIUSER_INSTALLMODE_CHANGE_MODE_FUNCTION`

Provide a callback function when the current install mode changes (user toggles between per-machine/per-user installation). Usually you'll want to use this to set the `$StartMenuFolder` variable. 

**Usage:**

```nsis
!define MULTIUSER_INSTALLMODE_CHANGE_MODE_FUNCTION PageInstallModeChangeMode
!insertmacro MULTIUSER_PAGE_INSTALLMODE 
...
Function PageInstallModeChangeMode
	!insertmacro MUI_STARTMENU_GETFOLDER "" $StartMenuFolder
FunctionEnd
```

### `MULTIUSER_INSTALLMODE_CHANGE_MODE_UNFUNCTION`

Same as `MULTIUSER_INSTALLMODE_CHANGE_MODE_FUNCTION`, but for the uninstaller.

**Usage:**

```nsis
!define MULTIUSER_INSTALLMODE_CHANGE_MODE_UNFUNCTION un.PageInstallModeChangeMode
!insertmacro MULTIUSER_PAGE_INSTALLMODE 
...
Function un.PageInstallModeChangeMode
    !insertmacro MUI_STARTMENU_GETFOLDER "" $StartMenuFolder
FunctionEnd
```

### ~~`MULTIUSER_INSTALLMODE_FUNCTION`~~

This callback is still supported in old code, but in new code you should use `MULTIUSER_INSTALLMODE_CHANGE_MODE_FUNCTION` instead.

### ~~`MULTIUSER_INSTALLMODE_UNFUNCTION`~~

This callback is still supported in old code, but in new code you should use `MULTIUSER_INSTALLMODE_CHANGE_MODE_UNFUNCTION` instead.
