# FujiNet Manual

The latest Arduino IDE (version 1.8.10 as of this writing) can be found here:

[https://www.arduino.cc/](https://www.arduino.cc/)

Software > Downloads > [Windows, MAC, or Linux]

To add ESP8266 Support to Arduino IDE

[https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/](https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/)

## Board settings:

![image alt text](image_0.png)


You also need: 
From Boards Manager: 

![image alt text](image_1.png)

**CRITICAL: USE VERSION 2.4.0 FOR NOW. **Later versions have bugs in the toolchain which prevent working binaries.

**This is the NodeMCU 1.0 board we are using:**

Longruner 2pcs WiFi Internet ESP8266 Module CP2102 ESP12E NodeMCU LUA Development BoardWi-Fi Wireless Micro Controller with GPIO pins Compatible with ArduinoIDE LKY69

Available from Amazon: [https://www.amazon.com/gp/product/B06X8ZJG87](https://www.amazon.com/gp/product/B06X8ZJG87)

**If your Arduino environment gets wonky:**

* Delete your Arduino directory

* Reinstall board support

* Re-install libraries needed.

Location of Arduino project directory:

* Windows: Documents\Arduino

* Linux: ~/arduino

* Mac: ~/arduino

## Programming your NodeMCU: 

### Replacing the Firmware

* Open atariwifi.ino in Arduino IDE [[https://gist.github.com/mozzwald/f84692d942111a29a6764c2f45a35152](https://gist.github.com/mozzwald/f84692d942111a29a6764c2f45a35152)]

* Remove NodeMCU board from test board, if needed.

* Plug in NodeMCU board, check for teal LED

* Set board settings as above, ensure COM port is set correctly to your board.

* In Arduino IDE press the Upload toolbar button.![image alt text](image_2.png)

* Resize the status area below if needed to see the output from the compiler and the programming tool.

* The blue LED on the NodeMCU should start flashing, indicate receipt of flash data.

* You should also see an indication that the device is being flashed, an example of a successful flash, is below:![image alt text](image_3.png)

### Replacing the Filesystem Contents

We are currently setting aside one megabyte of space in the 4 megabyte flash RAM to hold data files for different purposes. For now, this is all treated as a SPIFFS file-system. You can replace the data on the SPIFFS file system, without needing to re-flash the firmware, but you do need to flash the SPIFFS area, at least once.

* If you haven’t installed the ESP8266 Sketch Data Upload tool, please do so, you can grab it here: [https://github.com/esp8266/arduino-esp8266fs-plugin](https://github.com/esp8266/arduino-esp8266fs-plugin) and follow the instructions to install into your $ARDUINO/tools folder.

* Currently, we use one file, ‘autorun.atr’ which lives in the data/ directory. This is an ATR formatted, single density disk. (yes, it’s ATR now)

* If replacing, please place any contents you want on the filesystem into data/ This is currently ATR images, but may be other things as we develop things out.

* Select ESP8266 Sketch Data Upload

* If working correctly, you’ll see a list of files being pushed to the SPIFFS, and their address locations, followed by a status display of flashing. It copies an entire 1 megabyte image to the SPIFFS, so this takes a few minutes

# Currently Working on

* Improving SIO timings, I suspect they are marginal

* Implementing a TNFS client for network filesystem, based on protocol specification here: [http://spectrum.alioth.net/svn/filedetails.php?repname=Spectranet&path=%2Ftrunk%2Ftnfs%2Ftnfs-protocol.txt&fbclid=IwAR1Ufed88zCmVzch5Kqo3ccM7GYpDJaZHnX30g9LKWNL9lV5zD2GaU3iaO4](http://spectrum.alioth.net/svn/filedetails.php?repname=Spectranet&path=%2Ftrunk%2Ftnfs%2Ftnfs-protocol.txt&fbclid=IwAR1Ufed88zCmVzch5Kqo3ccM7GYpDJaZHnX30g9LKWNL9lV5zD2GaU3iaO4) It runs over UDP, so should be trivial to implement.

# Need to figure out

* NAT-UPnP port forwarding for UDP for TNFS service

* How to properly handle UDP traffic in Arduino. Argh.

# SIO Commands

This is a list of the Proposed SIO commands for given device classes.

## Network Emulation

<table>
  <tr>
    <td>Device</td>
    <td>Command</td>
    <td>Aux1</td>
    <td>Aux2</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>$70</td>
    <td>$00</td>
    <td>$00</td>
    <td>$00</td>
    <td>Reset Adapter</td>
  </tr>
  <tr>
    <td>$70</td>
    <td>‘!’</td>
    <td>$00</td>
    <td>$00</td>
    <td>Get Network Information</td>
  </tr>
  <tr>
    <td>$70</td>
    <td>‘M’</td>
    <td>DD*</td>
    <td>DM*</td>
    <td>Mount Disk
Data is <host.com>/disk_image.atr</td>
  </tr>
  <tr>
    <td>$70</td>
    <td>‘U’</td>
    <td>DD*</td>
    <td>00</td>
    <td>Unmount (umount) disk</td>
  </tr>
  <tr>
    <td>$70</td>
    <td>‘&’</td>
    <td>$HT</td>
    <td>$00</td>
    <td>Send back handler</td>
  </tr>
  <tr>
    <td>$7n</td>
    <td>‘O’</td>
    <td>$CT</td>
    <td>$00</td>
    <td>Open network connection
Data is <HOST.COM>:PORT#</td>
  </tr>
  <tr>
    <td>$7n</td>
    <td>‘C’</td>
    <td>$CT</td>
    <td>$00</td>
    <td>Close network connection</td>
  </tr>
  <tr>
    <td>$7n</td>
    <td>‘R’</td>
    <td>$00</td>
    <td>$00</td>
    <td>Read bytes from connection</td>
  </tr>
  <tr>
    <td>$7n</td>
    <td>‘P’</td>
    <td>$00</td>
    <td>$00</td>
    <td>Put bytes from connection</td>
  </tr>
  <tr>
    <td>$7n</td>
    <td>‘S’</td>
    <td>$00</td>
    <td>$00</td>
    <td>Anything waiting? (STATUS)</td>
  </tr>
</table>


* DD is Disk device # (aka $31 for D1:)

* DM is Disk Mode (D0 = Read, D1 = Write)

* HT is handler type (D0 = RS232, D1 = Network)

* X is 1-8, allowing 8 max connections.

* CT = (1 = TCP, 2 = UDP)

# Current Schematic

![image alt text](image_4.png)

# External Documents

* [https://docs.google.com/spreadsheets/d/1qEPPM3-gqzfHsogJYuVXqhbvSSsgxdQMb_KGfpoV9KI/edit#gid=0](https://docs.google.com/spreadsheets/d/1qEPPM3-gqzfHsogJYuVXqhbvSSsgxdQMb_KGfpoV9KI/edit#gid=0) (the pins used by AtariWiFi)

# Firmware Development

[https://cc65.github.io/getting-started.html#Windows](https://cc65.github.io/getting-started.html#Windows)

# SIO Reference Material

See "Chapter 9: Serial I/O (SIO) Bus" starting on page 151. 

[http://www.virtualdub.org/downloads/Altirra%20Hardware%20Reference%20Manual.pdf](http://www.virtualdub.org/downloads/Altirra%20Hardware%20Reference%20Manual.pdf)

# TNFS Protocol 

[http://spectrum.alioth.net/svn/filedetails.php?repname=Spectranet&path=%2Ftrunk%2Ftnfs%2Ftnfs-protocol.txt](http://spectrum.alioth.net/svn/filedetails.php?repname=Spectranet&path=%2Ftrunk%2Ftnfs%2Ftnfs-protocol.txt)

# Code Examples

**[http://github.com/tschak909/atariwif**i](https://github.com/tschak909/atariwifi)

**https://github.com/mozzwald/Zimodem/tree/atari**

**[https://github.com/mozzwald/FujiNet-MIDIMaz**e](https://github.com/mozzwald/FujiNet-MIDIMaze)

# Example Videos

[AtariWiFi ESP8266 SIO Network Adapter: test program #5](https://www.youtube.com/watch?v=bOAFM9-drHE)

[#AtariWiFi Network Adapter test program #5 Now Working](https://www.youtube.com/watch?v=i4b0jA51fiI)

[#AtariWiFi Test Program #7 - Booting disk off the Internet!](https://www.youtube.com/watch?v=Kex-xIzM2bY)

[#AtariWiFi Test Program #8: Show Network Info](https://www.youtube.com/watch?v=CyrfBKHg4VU)

[#AtariWiFi Test Program #7 on Ben Heck Atari XE Laptop #2](https://www.youtube.com/watch?v=hI_MvmELmeM)

[#AtariWiFi Test #9 Writing Network Configuration](https://www.youtube.com/watch?v=Rxp8kshMJeI&t=6s)

[#FujiNet aka #AtariWiFi Test #10 - Read and Write!](https://www.youtube.com/watch?v=d8zrEs6NBps)

[#FujiNet Test #11: Wi-Fi Network Scan](https://www.youtube.com/watch?v=OW6Mh3pJwT4&t=110s)

[#FujiNet Test #11 as a C program](https://www.youtube.com/watch?v=BWfXG9ATokM)

[#FujiNet Test #12 - Listing TNFS directory.](https://www.youtube.com/watch?v=DkXE7jTJMXg)

[#FujiNet Test #13 - First breath of the N: Device!](https://www.youtube.com/watch?v=Ep8ooTKDMoU)

[Josh’s (48KRAM) 2019-11-22 Twitch Stream](https://www.twitch.tv/videos/511966022?t=00h01m33s)

[Diskulator Video](https://www.youtube.com/watch?time_continue=135&v=jfmo4vXV8PY&feature=emb_title)

[#FujiNet Test #16 - Hello World from CIO!](https://www.youtube.com/watch?v=HC0WEprXUa8)