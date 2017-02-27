### `MULTIUSER_RegistryAddInstallInfo`
This macro writes proper uninstall information to the Windows registry. Insert it in your code right after the `WriteUninstaller`.

**Usage:**
```nsis
Section "Core Files (required)" SectionCoreFiles
    SectionIn 1 2 3 RO

    ; uninstall previous version

    SetOutPath $INSTDIR
    ; Write uninstaller and registry uninstall info as the first step,
    ; so that the user has the option to run the uninstaller if sth. goes wrong 
    WriteUninstaller "${UNINSTALL_FILENAME}"			
    !insertmacro MULTIUSER_RegistryAddInstallInfo ; add registry keys	
SectionEnd
```

### `MULTIUSER_RegistryRemoveInstallInfo`
This macro removes the uninstall information from the Windows registry. Insert it as the final step in your uninstaller, usually inside a hidden section that executes as the last section.

**Usage:**
```nsis
Section "-Uninstall" 
    ; Remove the uninstaller from registry as the very last step - if sth. goes wrong, let the user run it again
    !insertmacro MULTIUSER_RegistryRemoveInstallInfo 
		
    Delete "$INSTDIR\${UNINSTALL_FILENAME}"	
    RMDir "$INSTDIR"  		
SectionEnd
```
