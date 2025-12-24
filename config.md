LabFyre still has all the config files available to you from labwc, that being: [autostart], [environment], [shutdown], [rc.xml](https://github.com/FyreX-opensource-design/labFyre/wiki/config#:~:text=via%20Ximport.-,rc.xml,-rc.xml%20contains), [menu.xml], & [themerc-override]. But it also adds a [reconfigure] script that runs when labwc is told to reload its configs. Additionally, [rc.xml](https://github.com/FyreX-opensource-design/labFyre/wiki/config#:~:text=via%20Ximport.-,rc.xml,-rc.xml%20contains) can import other XML files via [Ximport](https://github.com/FyreX-opensource-design/labFyre/wiki/config#:~:text=%3C/labwc_config%3E-,Ximport,-you%20can%20also).

# rc.xml

rc.xml contains most of the functional things for your config setup. Keybinds, device input, workspaces, window rules... they're all here.

you're config must be wrapped like this in the main file.

```xml
<?xml version="1.0"?>
<labwc_config>

<!-- settings -->

</labwc_config>
```

### Ximport
you can also import other xml files via...

```xml
<?xml version="1.0"?>
<labwc_config xmlns:xi="http://www.w3.org/2001/XInclude">

  <xi:include href="keybinds.xml" />
  <xi:include href="mousebinds.xml" />

  <!-- rest of configuration -->
</labwc_config>
```
the import paths can be absolute or relative to the main file.

## keyboards and keybinds

everything involving your keyboard devices is under `<keyboard>`

### numlock

values: [on|off]

When recognizing a new keyboard enable or disable Num Lock.
Default is unset.

### layoutScope

values: [global|window]

Stores the keyboard layout either globally or per window and restores
it when switching back to the window. Default is global.

### keybind

this option has a slew of values not in mainline Labwc, all of them listed below.
```xml
<keybind key="" layoutDependent="" onRelease="" allowWhenLocked="" 
toggleable="yes" id="sticky_8" deviceBlacklist="device A,device B" 
deviceWhitelist="device C,device D">
```

* key: determines what key combo triggers the action
  * modifiers are:
    *	S (shift),
    *	C (control),
    *	A or Mod1 (alt),
    *	H or Mod3 (hyper),
    *	W or Mod4 (super / logo),
    *	M or Mod5 (meta)
  * other valid keys are
    * Print (PrtSc)
    * XF86 keys
* layoutDependent: make this keybind depend on the currently active keyboard layout
  * values: [yes|no]
  * default: no
* allowWhenLocked: makes this keybind work even if the screen is locked
  * values: [yes|no]
  * default: no
* onRelease: triggers keybind on release of the keys
  * values: [yes|no]
  * default: no
* toggleable, id, enabled: all 3 of these values make the keybind togglable via shell commands
  * togglable must be set to "yes" for any of this to take effect
  * enabled determines if it's on or off on startup or reload. defaults to "yes"
  * id is the id you can pass to the flag to toggle the keybind, this must be set when making a keybind togglable
* deviceBlacklist & deviceWhitelist: CSV of device names that are either prevented from (blacklist,) or only able to (whitelist,) trigger that keybind.
  * blacklist takes precedence if both have the same device name
  * you can get device names via tools like `evtest`
* conditionCommand & conditionValues
  * conditionCommand takes the path to a command on your system, this can be anything, but it's prudent that it has fast execution
  * conditionValues takes a CSV of valid outputs that will allow the keybind to trigger

this all triggers in this order: whitelist > blacklist > conditional > toggle > the keybind action
