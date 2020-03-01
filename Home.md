This piece of equipment was created to make the measurement of PCBs in enclosures possible.
The device consists of the base module and adapters. It is possible to connect the sensors in several ways:
- directly using screw terminals
- with long IDC cable. Length does not matter since the connectivity is with 4 wires
- with 4 FFC/FPC jumpers. Each jumper supports up to 2 sensors. Jumpers up to 61cm are available
- combination of IDC cable and FFC/FPC jumpers.

The main idea behind using the FFC/FPC jumpers is that they can be easily inserted using enclosure slots and do not affect the airflow.

The power supply is very flexible and supports
- USB micro
- 5..12V DC entry
- PoE/PoE+

The base module consists of:
- ARM CPU compatible with Arduino M0,
- 8 x MAX31865ATP+ PT to digital converters, 
- 8 switches for selection of PT100/PT1000 sensors
- low cost 1.8" TFT display
- Ethernet port based on Wiznet chip with PoE
- 6 buttons
- SD and micro SD card reader
- battery-backed RTC with RAM (MCP79411-I/SN)
- 256kb EEPROM
- 16Mb external FLASH
- RTC with battery backup

The enclosure consists of 2 parts and 5 buttons.
It was designed for 3d-printing.

The PT100/PT1000 sensors are available in multiple forms and can be also directly soldered to the FFC jumpers. Alternatively, if there is enough space, they can be soldered to the tiny PCB adapters

![](https://github.com/gkasprow/temperature-logger/blob/master/DOC/render.jpg)

