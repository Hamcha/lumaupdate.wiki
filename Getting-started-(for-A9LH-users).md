Arm9loaderhax support is the default in Luma Updater so unless you need particular options (path changing or disabling backups) you might not need a configuration file at all and therefore just install the CIA and go.

For more in-depth information about the configuration file, see the [related page](Configuration).

## Quick start

1. Install Luma Updater, either as a 3dsx file or as CIA
2. Do you need path changing / use BootAnim9 or any other payload before Luma3DS?  
   Continue to Step 2a if so, otherwise you're done!
   
   2a. Create a file called `lumaupdater.cfg` in the root of your SD card (otherwise, one of the paths specified in [this page](Configuration)) with the following content:<pre><code>payload path = /path/to/luma.bin</code></pre>

You're done, it's that simple!

Happy updating!