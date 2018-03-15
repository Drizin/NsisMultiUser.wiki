All return codes are passed from the inner instance to the outer instance and from the uninstaller to the installer.

All error codes are in decimal notation for easier debugging.

In order to get the return code of the uninstaller (from the NSIS script, Windows command-line or a program), it has to be executed with the `_?` parameter to prevent it from copying itself to the temporary directory (see the demos).

# Standard NSIS Return Codes

The standard NSIS return codes are supported. They are:

### `0`

Normal execution (no error).

### `1`

Installation aborted by user (Cancel button).

### `2`

Installation aborted by script.

# NsisMultiUser Return Codes

The following are additional return codes defined by the script:

### `MULTIUSER_ERROR_INVALID_PARAMETERS (666660)`

Invalid combination of command-line parameters.

### `MULTIUSER_ERROR_ELEVATION_NOT_ALLOWED (666661)`

Elevation is restricted by `MULTIUSER_INSTALLMODE_ALLOW_ELEVATION` or `MULTIUSER_INSTALLMODE_ALLOW_ELEVATION_IF_SILENT`.

### `MULTIUSER_ERROR_NOT_INSTALLED (666662)`

Returned from the uninstaller when no version is installed.

### `MULTIUSER_ERROR_ELEVATION_FAILED (666666)`

Returned by the outer instance when the inner instance cannot start (user aborted elevation dialog, Logon service not running, UAC is not supported by the OS, user without admin privileges is used in the runas dialog), or was started, but did not have admin rights.

### `MULTIUSER_INNER_INSTANCE_BACK (666667)`

Returned by the inner instance when the user presses the Back button on the first visible page (display outer instance).

# Other Return Codes

All other codes are Windows error codes returned by the `GetLastError` function.