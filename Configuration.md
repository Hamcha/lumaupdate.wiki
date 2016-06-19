Behavior of Luma Updater can be customized via configuration file.

### Where to put the configuration file

The configuration file must be located in any of the following locations:

- /lumaupdater.cfg
- /3DS/lumaupdater.cfg
- /luma/lumaupdater.cfg

If using Luma Updater as a .3dsx (via hblauncher), you can also put the configuration file in the same folder as the .3dsx file

### Available options

Each option in the configuration file is specified as `key = value` (for example `log enable = yes`). if omitted, options will assume their defaults, except for `payload path` which is required for the time being.

Available options are:

- `payload path` Path to the A9LH Luma3DS payload (default arm9loaderhax.bin), must be specified as a UNIX-style path and include the filename
- `backup` Enable or disable saving of payloads before upgrading them (default enabled), must be `yes` or `no`
- `selfupdate` Enable or disable updating of the updater (default enabled), must be `yes` or `no`
- `log enable` Enable or disable saving of log files with updating progress (for debugging in case of errors), must be `yes` or `no`