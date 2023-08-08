
# Everything is a file in linux

In order to use bash to control sensors, the pin must be exported first.

`echo 24 > /sys/class/gpio/export`

It will then appear like so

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
```


