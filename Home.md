`xpower` is a power management tool.
Numerous tools for this purpose exist yet none integrates the screen brightness.
This is because the separation between system services (power) and X sessions (screen).

Instead, `xpower` uses a file-based approach, limiting the number of supported systems.

This wiki discusses on the topic and serves as a documentation of the development.

## Resources

The following resources were considered in the development of `xpower`.

* [1] https://askubuntu.com/questions/285434/is-there-a-power-saving-application-similar-to-jupiter
* [2] https://help.ubuntu.com/community/PowerManagement/ReducedPower
* [3] https://askubuntu.com/questions/765840/does-pm-powersave-start-automatically-when-running-on-battery
* [4] https://wiki.archlinux.org/index.php/Udev
* [5] https://askubuntu.com/questions/149054/how-to-change-lcd-brightness-from-command-line-or-via-script
