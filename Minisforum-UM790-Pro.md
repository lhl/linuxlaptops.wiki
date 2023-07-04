Not quite a laptop, but running with a AMD Ryzen 7940U mobile board in a MiniPC/NUC form factor, so potentially relevant.

# Hardware
```
sensors-detect
lshw
dmesg
i2cdetect -l
decode-dimm
```

# Projects
* Make sure our logger works
* SPD output - can we get memory temperature?
* RyzenAdj - see what we can get for tuning
* fan-control - I2C or ACPI?


# DUMP
https://raw.githubusercontent.com/wiki/lhl/linuxlaptops/Mechrevo%20Code%2001%20(TongFang%20PF5NU1G)%20Information%208009025fdefc40118ab0ea973e7e0988/TongFang%20EC%20and%20WMI%20Stuff%20298187ff605a4d20a09658bec918cbf9.md


https://www.reddit.com/r/MiniPCs/comments/129x0mm/minisforum_um_series_fixes_megathread/

https://www.flashrom.org/Flashrom

Fans
https://askubuntu.com/questions/1145968/how-to-see-all-my-fans-in-sensors
https://forum.manjaro.org/t/asus-zenbook-um3402ya-fan-doesnt-work-at-all/137612
https://wiki.gentoo.org/wiki/Fan_speed_control/lm_sensors%27_fancontrol
https://askubuntu.com/questions/22108/how-to-control-fan-speed

https://absolutelybaching.com/minisforum-um250-thermals/

https://itsfoss.com/coolero/

https://github.com/lm-sensors/lm-sensors/issues/154
https://github.com/t-8ch/linux-gigabyte-wmi-driver

FE: https://github.com/Rem0o/FanControl.Releases/tree/master

HW Support
https://github.com/LibreHardwareMonitor/LibreHardwareMonitor
https://github.com/falahati/NvAPIWrapper

Framework Fan Control
https://community.frame.work/t/changing-the-fan-temperture-points-with-ectool/17355
https://www.howett.net/posts/2021-12-framework-ec/