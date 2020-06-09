## For this test, you will need

* Atari Computer
* #FujiNet
* Working Internet Connection
* Web Browser (Chrome currently broken!), on a PC or other suitable device.

## Steps

1. Power on FujiNet
2. Power on Atari
3. Boot into Config
4. Press C to show configuration
5. Make note of the hostname, you will connect to it in a web browser. Press a key to return to Hosts/drives.
6. If you do not have a host for atari-apps.irata.online, edit one of the host slots to add it to the list.
7. Select atari-apps.irata.online from hosts. Disk Images should appear.
8. Select Tests folder
9. Select printing-test.atr
10. Mount in D1:
11. Mount as R/O. Ensure that printing-test is mounted as R in D1:
12. Press OPTION to boot. hold OPTION to disable BASIC, if needed.
13. Wait for DOS XL.
14. Go to the hostname, in your web browser, e.g. http://espressif/ FujiNet Web Admin should appear.
15. Scroll to bottom of page. 
16. Select Atari 820 from Change Printer Type. Press Change.
17. Verify printer type is now Atari 820 on P1:
18. At DOS XL command prompt, type the following:
```
D1:COPY GPL40.TXT P:
```
19. Verify that 

## Expected Result

* Two PDF files, containing 40 and 80 column printed output of the GNU Public License 3.0