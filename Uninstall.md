<!-- # Ndoejs Uninstall -->
# Nodejs
## Linux
Ops! 

## Windoes
1. Run npm cache clean --force

2. Uninstall from Programs & Features with the uninstaller.

3. Reboot (or you probably can get away with killing all node-related processes from Task Manager).

4. Look for these folders and remove them (and their contents) if any still exist. Depending on the version you installed, UAC settings, and CPU architecture, these may or may not exist:

- `C:\Program Files (x86)\Nodejs`
- `C:\Program Files\Nodejs`
- `C:\Users\{User}\AppData\Roaming\npm` (or `%appdata%\npm`)
- `C:\Users\{User}\AppData\Roaming\npm-cache` (or `%appdata%\npm-cache`)
- `C:\Users\{User}\.npmrc` (and possibly check for that without the . prefix too)
- `C:\Users\{User}\AppData\Local\Temp\npm-*`

5. If it's still not uninstalled, type where node at the command prompt and you'll see where it resides -- delete that (and probably the parent directory) too.

6. Reboot, for good measure.

https://stackoverflow.com/questions/20711240/how-to-completely-remove-node-js-from-windows

## Mac
Ops! 

# Nvm
## Linux
Ops! 