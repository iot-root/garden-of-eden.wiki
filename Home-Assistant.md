# Home Assistant 
The mqtt.py contains the topic discovery for HomeAssistant (HASS)

## HASS Setup
1. Make sure you add the MQTT integration.


## PI Setup


**Install MQTT Broker**
Note: you can run the broker on any device, it doesnt have to live on the pi.


Update packages:

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install -y mosquitto mosquitto-clients
sudo systemctl enable mosquitto.service
sudo systemctl status mosquitto.service
```

Create your broker username and password:
> Note: we will have to update the `.env` so `mqtt.py` and `config.py` can pull them in.

    mosquitto_passwd -c /etc/mosquitto/passwd <some_username>

Run `sudo nano /etc/mosquitto/mosquitto.conf` to edit the config file and paste the following:

```
#/etc/mosquitto/mosquitto.conf

pid_file /run/mosquitto/mosquitto.pid

persistence true
persistence_location /var/lib/mosquitto/

log_dest file /var/log/mosquitto/mosquitto.log

listener 1883 0.0.0.0

allow_anonymous false
password_file /etc/mosquitto/passwd

include_dir /etc/mosquitto/conf.d
```

Restart the service to ensure the latest config settings are being used:

    sudo systemctl restart mosquitto.service

check everything is running:

    sudo systemctl status mosquitto.service

To test out your broker:

    mosquitto_pub -h localhost -t testtopic -m "Hello, MQTT!" -u "yourusername" -P "yourpassword"


