
# Everything is a file in linux

In order to use bash to control sensors, the pin must be exported first.

## Add yourself to gpio

Add gpio to your user:

    `sudo usermod -aG gpio $USER`

Make group active immediately (i.e. no need to sign out): 

    `newgrp gpio`

## Overview

### Export

To use the gpio pins you will first need to export them telling the system they are in use like so:

    `echo 24 > /sys/class/gpio/export`

The pin will then appear under the directory `/sys/class/gpio`: 

```
gardyn-01:/sys/class/gpio $ ls -la /sys/class/gpio
total 0
drwxrwx---  2 root gpio    0 Aug  8 15:18 .
drwxr-xr-x 51 root root    0 Aug  8 14:51 ..
-rwxrwx---  1 root gpio 4096 Aug  8 15:18 export
lrwxrwxrwx  1 root gpio    0 Jul 30 16:31 gpio13 -> ../../devices/platform/soc/20200000.gpio/gpiochip0/gpio/gpio13
lrwxrwxrwx  1 root gpio    0 Aug  8 15:13 gpio18 -> ../../devices/platform/soc/20200000.gpio/gpiochip0/gpio/gpio18
lrwxrwxrwx  1 root gpio    0 Aug  8 15:18 gpio24 -> ../../devices/platform/soc/20200000.gpio/gpiochip0/gpio/gpio24
lrwxrwxrwx  1 root gpio    0 Jul 30 16:31 gpio25 -> ../../devices/platform/soc/20200000.gpio/gpiochip0/gpio/gpio25
lrwxrwxrwx  1 root gpio    0 Jul 30 16:30 gpiochip0 -> ../../devices/platform/soc/20200000.gpio/gpio/gpiochip0
-rwxrwx---  1 root gpio 4096 Jul 30 16:30 unexport
```

## Pump 

```
# Export
echo 24 > /sys/class/gpio/export
# Turn Pump ON
echo 1 > /sys/class/gpio/gpio24/value
# Turn Pump OFF
echo 1 > /sys/class/gpio/gpio24/value
# Read Pump Value
cat /sys/class/gpio/gpio24/value
```

## Light

> Note: In order to turn on/off ligth from bash, you will need to turn off first via your mobile app.
> I need to investigate why that is but it must have a monitor or process using it.

```
# Export
echo 18 > /sys/class/gpio/export
# Turn ON
echo 1 > /sys/class/gpio/gpio18/value
# Turn OFF
echo 0 > /sys/class/gpio/gpio18/value
# Read Value
cat /sys/class/gpio/gpio18/value
```

## Button

Settings:
``
active_low = 0
direction  = in
edge       = falling
``


```
# Export
echo 13 > /sys/class/gpio/export
# Set as input
echo "in" > /sys/class/gpio/gpio13/direction
# Detect input on falling edge, pin is pulled high
echo "falling" > /sys/class/gpio/gpio13/edge
# Pull input high, pressing pulls low
echo "0" > /sys/class/gpio/gpio13/active_low
# Read value
cat /sys/class/gpio/gpio13/value
```



