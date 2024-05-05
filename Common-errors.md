Make sure your activate python virtual environment before you install with pip

    source venv/bin/activate

#### Can't connect to pigpio at localhost(8888)

Run `netstat -tulpn | grep 8888`, if you see no results Run `sudo pigpiod`.

#### ModuleNotFoundError: No module named 'ina219'

Use `pip install pi-ina219` to fix the error

#### ModuleNotFoundError: No module named 'board'

Use `pip install adafruit-blinka`

#### ModuleNotFoundError: No module named 'adafruit_ahtx0'

Use `pip install adafruit-circuitpython-ahtx0`

#### ModuleNotFoundError: No module named 'adafruit_pct2075'

Use `pip install adafruit-circuitpython-pct2075`

#### NoneType dotenv
```bash
pip uninstall python-dotenv
pip install python-dotenv
```

#### ModuleNotFoundError: No module named 'RPi._GPIO'
`pip install --force-reinstall --no-cache-dir --no-binary :all: RPi.GPIO`
