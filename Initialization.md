### `MULTIUSER_INIT`

You have to insert this macro in your .onInit function for the plugin to work. It is responsible for the proper initialization of the plugin in the installer.

**Usage:**

```nsis
Function .onInit
    ...
    !insertmacro MULTIUSER_INIT	  
FunctionEnd
```

### `MULTIUSER_UNINIT`

You have to insert this macro in your un.onInit function for the plugin to work. It is responsible for the proper initialization of the plugin in the uninstaller.

**Usage:**

```nsis
Function un.onInit
	...
	!insertmacro MULTIUSER_UNINIT	  
FunctionEnd
```
