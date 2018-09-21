The firmware is written on Arduino platform and designed for [Arduino IDE](https://www.arduino.cc/) and the [ESP8266 Arduino](https://github.com/esp8266/Arduino/) project.

You may find the firmware in the [HoneyESP](https://github.com/ridercz/HoneyESP/tree/master/HoneyESP) folder. All required libraries are part of default installation.

The code is fairly straightforward.

## Configuration

The only parameter you probably need to configure is `SDCARD_CS_PIN`. It defaults to `SS`, but on some boards you would need to manually specify pin where the `CS` of SD card module is connected to.

If you define `BLOCK_DATALOG_REQUEST` (off by default), requests to `/datalog.txt` will be blocked and the server would return `404 Not Found`. The only way to access the file would be by reading the SD card.

The `BLOCK_SSID_REQUEST` (on by default) blocks requests to `/ssid.txt` in the same fashion.

## Serial Debugging

The device can be conected to computer USB port where it emulates serial port with 9600 bps speed. Status messages and captured credentials are printed to this port.