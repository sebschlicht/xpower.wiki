Install `tlp` with a number of supporting packages [[1]](#resources).
Note that ThinkPad laptops have a broader range of options and packages.

    sudo apt-get install tlp tlp-rdw smartmontools ethtool

Install `pm-utils` and related scripts to toggle the screen brightness:

    sudo apt-get install pm-utils
    sudo install pm-utils/00-screen-brightness /etc/pm/sleep.d
    sudo install pm-utils/00-screen-brightness /etc/pm/power.d

## Resources

* [1] https://askubuntu.com/questions/285434/is-there-a-power-saving-application-similar-to-jupiter
* [2] https://help.ubuntu.com/community/PowerManagement/ReducedPower