If you have a board, either from us, or you've built one yourself, one way to test it is below:

* Install and Run Arduino IDE
[Arduino IDE download](https://www.arduino.cc/en/Main/Software)

* Install the ESP8266 or ESP32 Board Support Software, go into Tools->Board->Boards Manager, and select the appropriate board support. Use the latest version for both.

* Exit Arduino IDE; Install the ESP8266 or ESP32 Sketch Data Upload tool by unpacking it into your ~/Arduino/tools folder, if tools does not exist, create it.
[ESP8266 Sketch Data Upload Tool Download](https://github.com/esp8266/arduino-esp8266fs-plugin)
[ESP32 Sketch Data Upload Tool Download](https://github.com/me-no-dev/arduino-esp32fs-plugin)

* Clone the latest copy of the #FujiNet code from github.
[#FujiNet Github Repository](https://github.com/FujiNetWIFI/atariwifi)

* Open esp32/tests/config. (This will work for both boards)

* Connect your board to the USB port.

* Use the Upload function to upload the code to the board.

* Use the Tools->ESP8266 (or ESP32) Sketch Data Upload Tool to upload the data in the data/ directory (the ATR image)

* You can then connect the #FujiNet to the Atari, and attempt to boot.

IF all goes well, you will see the Network Configuration screen.

* Select your network, enter password if needed.

* at the host prompt, enter **fujinet.online** and press RETURN.

* Select a disk image with the arrow keys, and RETURN to select. 

* Before pressing RETURN, optionally hold down OPTION if BASIC is to be disabled.


