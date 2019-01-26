# Motor Shield Compatibility
There are three types of motor shields that are supported by DCC++ESP32: Arduino Motor Shield (or one of its clones), Pololu MC33926 and BTS7960B (frequently described as IBT_2).

## Arduino Motor Shield (or clones)
Currently the only motor shield that has been tested is the standard Arduino Motor Shield shown below:
![Arduino Motor Shield - Front](https://raw.githubusercontent.com/atanisoft/DCCppESP32/master/docs/motor-boards/arduino-shield.jpg)

Be sure to cut the traces shown below in GREEN (Brake Disable) and RED (VIN Connect). The Brake must be disabled as we are not using that feature, VIN must be disabled otherwise your track power supply will also feed the ESP32 at full power which will very likely cause irreparable damage the ESP32.
![Arduino Motor Shield - Back](https://raw.githubusercontent.com/atanisoft/DCCppESP32/master/docs/motor-boards/arduino-shield-back.jpg)

## Pololu MC33926
TBD

## BTS7960B
TBD

# ESP32 Compatibility
Testing has been done with a handful of ESP32 boards and so far all ESP32 boards will work with DCC++ESP32. Not all ESP32 boards will support more than one motor shield due to lack of Analog input capable pins. Some boards have plenty of Analog capable pins but most of them are not usable when WiFi is active, see issue: [arduino-esp32 #102](https://github.com/espressif/arduino-esp32/issues/102). As this issue is still pending a fix the only Analog pins that are usable for DCC++ESP32 are GPIO32 and above.

In addition to the issue with ADC2 any access to flash can cause the ESP32 to crash if that access happens to occur during an interrupt, which is almost 100% guaranteed as the DCC signal is generated via multiple Timer interrupts with very high frequency. As such using SPIFFS should be avoided. It is not known at this time if there are issues with SDCARD or SPI access. I2C can also be problematic if an interrupt is triggered between

## "WeMos" Uno ESP32
This board is not made by WeMos.cc but is silkscreened with their logo on the back side.
![Lily GO ESP32](https://raw.githubusercontent.com/atanisoft/DCCppESP32/master/docs/esp32-boards/LilyGO-esp32-uno.jpg)

This is the easiest board to get working with DCC++ESP32 as it has the Arduino Uno R3 pin layout. However, due to the GPIO pin assignment for the Analog headers a few jumpers will be required on the motor shield as shown in the top picture for the Arduino Motor Shield (A0 -> A2, A1 -> A3). This board has four usable Analog pins: A2 (GPIO35), A3 (GPIO34), A4 (GPIO36/SVP), A5 (GPIO39/SVN). As such it can support at most two motor shields (with two track outputs each).
### Recommended Config.h settings
| VAR | VALUE | NOTE |
| --- | ----- | ---- |
| MOTORBOARD_ENABLE_PIN_MAIN | 25 ||
| MOTORBOARD_CURRENT_SENSE_MAIN | ADC1_CHANNEL_0 | GPIO 36, SVP.<br/>For Arduino Motor Shield usage, add a jump from A0 to A4 on the motor shield. This is required as A0 is connected to ADC2_CHANNEL_2 which is not usable when WiFi is active.<br/>It is also possible to jumper A0 to A3 which is GPIO 35 on this board, if you use this option use ADC1_CHANNEL_7 which maps to this pin.|
| MOTORBOARD_ENABLE_PIN_PROG | 23 ||
| MOTORBOARD_CURRENT_SENSE_PROG | ADC1_CHANNEL_3 | GPIO 39, SVN.<br/>For Arduino Motor Shield usage, add a jump from A1 to A5 on the motor shield. This is required as A1 is connected to ADC2_CHANNEL_0 which is not usable when WiFi is active. <br/>It is also possible to jumper A1 to A4 which is GPIO 34 on this board, if you use this option use ADC1_CHANNEL_6 which maps to this pin.|
| DCC_SIGNAL_PIN_OPERATIONS | 19 ||
| DCC_SIGNAL_PIN_PROGRAMMING | 18 ||

## "WeMos" D1 Mini ESP32
This is another of the WeMos clone boards that is also not made by WeMos.
![WeMos D1 Mini ESP32 - Front](https://raw.githubusercontent.com/atanisoft/DCCppESP32/master/docs/esp32-boards/esp32-D1_mini.jpg) ![WeMos D1 Mini ESP32 - Back](https://raw.githubusercontent.com/atanisoft/DCCppESP32/master/docs/esp32-boards/esp32-D1_mini-back.jpg)

This board has six usable Analog inputs (SVP/GPIO36, SVN/GPIO39, GPIO35, GPIO33, GPIO34, GPIO32) so it can support up to three motor shield (with two track outputs).

## ESP32 Development board
This is one of the best boards out there as it fits in a breadboard easily.
![ESP32 DevKit](https://raw.githubusercontent.com/atanisoft/DCCppESP32/master/docs/esp32-boards/esp32-dev.jpg)

This board has six usable Analog inputs (SVP/GPIO36, SVN/GPIO39, GPIO35, GPIO33, GPIO34, GPIO32) so it can support up to three motor shield (with two track outputs).

### Recommended Config.h settings
| VAR | VALUE | NOTE |
| --- | ----- | ---- |
| MOTORBOARD_ENABLE_PIN_MAIN | 25 ||
| MOTORBOARD_CURRENT_SENSE_MAIN | ADC1_CHANNEL_0 | GPIO 36, SVP|
| MOTORBOARD_ENABLE_PIN_PROG | 23 ||
| MOTORBOARD_CURRENT_SENSE_PROG | ADC1_CHANNEL_3 | GPIO 39, SVN|
| DCC_SIGNAL_PIN_OPERATIONS | 19 ||
| DCC_SIGNAL_PIN_PROGRAMMING | 18 ||

## ESP32 Lolin OLED
This board is common on Aliexpress or similar sites and includes an OLED screen on the chip.
![ESP32 Lolin OLED](https://raw.githubusercontent.com/atanisoft/DCCppESP32/master/docs/esp32-boards/esp32-lolin-oled.jpg)

This board only has two usable Analog pins (SVP/GPIO36, SVN/GPIO39) so it can only support one motor shield (with two track outputs).

### Recommended Config.h settings
| VAR | VALUE | NOTE |
| --- | ----- | ---- |
| MOTORBOARD_ENABLE_PIN_MAIN | 25 ||
| MOTORBOARD_CURRENT_SENSE_MAIN | ADC1_CHANNEL_0 | SVP on silkscreen (pin farthest from OLED screen on short header side) |
| MOTORBOARD_ENABLE_PIN_PROG | 14 ||
| MOTORBOARD_CURRENT_SENSE_PROG | ADC1_CHANNEL_3 | SVN on silkscreen (pin farthest from OLED screen on long header side) |
| DCC_SIGNAL_PIN_OPERATIONS | 26 ||
| DCC_SIGNAL_PIN_PROGRAMMING | 12 ||
| INFO_SCREEN_SDA_PIN | 5 | see note below |
| INFO_SCREEN_SCL_PIN | 4 | see note below |
| INFO_SCREEN_OLED | true ||
| OLED_CHIPSET | SH1306 ||
| INFO_SCREEN_OLED_I2C_ADDRESS | 0x3C ||
| INFO_SCREEN_OLED_VERTICAL_FLIP | false ||
| INFO_SCREEN_OLED_LINES | 5 ||

**NOTE:** This board does not use the standard SDA/SCL pins and until Arduino-ESP32 supports the D-Duino32 variant SDA/SCL must be defined in Config.h as above.