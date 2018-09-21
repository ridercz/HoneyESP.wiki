The **HoneyESP Project** is fake captive portal/honeypot for ESP8266-based microcontroller boards (NodeMCU, Wemos D1 etc).

* [Hardware setup](Hardware)
* [SD card configuration](SD)
* [Building firmware](Firmware)
* [Using the honeypot](Usage)

## Further Development Plans

The following features are planned for future development (pull requests welcome):

* More configuration options (host name, data file name, channel etc.).
* Multiple portal designs and SSIDs that can be changed on runtime.
* Optional support for OLED displays (showing number of connected clients, submitted forms etc.).
* Design for 3D printed case, possibly with embedded battery.
* Support for SPIFFS instead of SD card.
* Support for masked credentials (store or present only few characters and mask rest with asterisks).
