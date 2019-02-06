This project uses SD/MicroSD card for three purposes:

* Storing the portal website contents.
* Storing configuration (SSID name).
* Storing the captured credentials.

If you are used the SPIFFS version of firmware, the files are stored in the virtual file system instead of the card. The structure remains the same, though.

The card is to be formatted using the FAT file system. The SD library is not able to use long file names, so you have to conform to the 8.3 filenames.

## Captive Portal Website Contents

Root of the web site is root of the SD card. The default file is named `index.htm`. The [data](https://github.com/ridercz/HoneyESP/tree/master/HoneyESP-SD/data) folder contains default portal implementation. For practical reasons you'll probably need to change the site graphics.

### The Login Postback URL

The `/login.htm` is specially handled by firmware. It expects the following arguments via HTTP GET or POST:

Name  | Meaning
----- | -----------------------------
`svc` | Service name (ie. _Facebook_)
`usr` | User name, login, e-mail etc.
`pwd` | User password

Upon calling this URL, these values are stored in `datalog.txt` file. The request is then redirected to `/error.htm` file. This file is expected to show some generic error message about failed authentication.

## Configuration

The SSID configuration is stored in the `ssid.txt` file. Entire contents of this file is used as the SSID, so don't end it with `CR`/`LF`.

If this file is not found, HoneyESP will default to `HoneyESP-xx:xx:xx:xx:xx:xx` where the `xx` represents its MAC address.

## Results

Results are stored in `datalog.txt` file. It contains TAB-separated values:

    svc \t usr \t pwd

With every reboot separate comment line is written to the file in the following format:

    ; SSID = ssid_used

You may use to determine which catches relate to which use.