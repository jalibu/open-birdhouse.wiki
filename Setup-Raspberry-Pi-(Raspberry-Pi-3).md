Use Raspberry Pi Imager to create your SD Card.
Make sure to download Raspberry Pi OS Buster, because Motioneye does not support Raspberry Pi OS Bullseye at the moment.

## Headless setup Raspberry
Enable SSH `touch /Volumes/boot/ssh`  
Create file for WLAN credentials `touch /Volumes/boot/wpa_supplicant.conf`

Add this into the file
```
country=DE
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="NETWORK-NAME"
    psk="NETWORK-PASSWORD"
}
```