The SPIFFS version (`HoneyESP-SPIFFS`) has support for boards based on ESP32 as well. The code is universal and thanks to `#ifdef` magic works on both ESP8266 and ESP32.

## Differences From ESP8266 Version

The first and main difference is that only SPIFFS variant is supposed. There is no support for SD card variant yet.

Second difference is that the [website contents and data files](SD) need to be uploaded using slightly different process:

### Install the Arduino ESP32FS Plugin

You have to do this only once.

1. Close all instances of Arduino IDE.
1. Download the latest version of the [Arduino ESP32FS Plugin](https://github.com/me-no-dev/arduino-esp32fs-plugin/releases/latest).
1. Create folder `tools` in your Arduino folder (ie. `C:\Users\username\Documents\Arduino\tools`).
1. Extract contents of the downloaded files there. It should extract to ie. `C:\Users\username\Documents\Arduino\tools\ESP32FS\tool\esp32fs.jar`).
1. Launch Arduino IDE.
1. You should see new menu item _Tools -> ESP32 Sketch Data Upload_ (do not click it now).

### Upload the Files to SPIFFS

You have to do this every time you'll modify the website contents. It will erase all previous data.

1. Create `data` folder under your sketch folder location (ie. `C:\Users\username\Documents\Arduino\HoneyESP-SPIFFS\data`).
1. Create/copy contents of what would be on [SD card](SD.md) to this folder.
1. Open the sketch `HoneyESP-SPIFFS` in Arduino IDE.
1. Choose in menu _Tools -> Partition Scheme -> Default_ (or any other partition scheme offering enough space for SPIFFS).
1. Close the _Serial monitor_ or _Serial plotter_ window if its open.
1. Click _Tools -> ESP32 Sketch Data Upload_. The tool will upload contents of your `data` folder to SPIFFS area of memory.