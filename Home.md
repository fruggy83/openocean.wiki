# Welcome to the openocean wiki!

## Supported devices

|Manufacturer | Device | EEP family  | EEP Types | Thing type| Pairing | Channels | hints |
|-------------|--------|-------------|-----------|-----------|---------|----------|-------|
| - | rocker switch | F6-02 | 01, 02 | rockerSwitch | Discovery | generalSwitch, rockerswitch | Can be used to send messages (generalSwitch) and/or receive messages (rockerswitch)
Eltako       | FSR14  | A5-38 | 08 (command 0x01) | centralCommand | teach-in | lightSwitch | 
Eltako       | FUD14  | A5-38 | 08 (command 0x02) | centralCommand | teach-in | dimmer | 
Eltako       | FSB14  | A5-3F | 7F | eltakoFSB | teach-in | rollershutter | to properly set percentage values, shuttime of rollershutter must be specified
Thermokon    | SR04P  | A5-10 | 06 | roomOperatingPanel | Discovery | temperature, setpoint | 

An excel file to create things and item can be found [here](stuff/openhab2.xlsx)

## How to add an Enocean-thing (Actuator, Sensor, Wallswitch, etc.) via PaperUi:

![](https://community-openhab-org.s3-eu-central-1.amazonaws.com/optimized/3X/e/c/ecd3cb7ffa9a86290c9e2eea5f79821b559ab66a_1_690x354.gif)
