# I get error "Can't connect to pigpio at localhost(8888)"

Run `netstat -tulpn | grep 8888`, if you see no results Run `sudo pigpiod` otherwise [open a new issue](https://github.com/iot-root/garden-of-eden/issues/new) 

# I get error "ModuleNotFoundError: No module named 'ina219'"

Use `pip install pi-ina219` to fix the error