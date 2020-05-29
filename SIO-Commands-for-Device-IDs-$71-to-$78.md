# SIO Commands for Device IDs $70 to $78

The following table shows the currently proposed SIO commands for Device $71 to $78 - The FujiNet Device itself.

| Command   | Description |
|---        |---
| 'O'       | [[N: SIO Command 'O' - Open]] |
| 'C'       | [[N: SIO Command 'C' - Close]] |
| 'R'       | [[N: SIO Command 'R' - Read]] |
| 'S'       | [[N: SIO Command 'S' - Status]] |
| 'W'       | [[N: SIO Command 'W' - Write]] |
| $FE       | [[N: SIO Command $FE - Set Prefix]] |
| $FF       | [[N: SIO Command $FF - Query for Special Command DSTATS]] |

Any commands not listed here are considered special, and are sent to the underlying protocol to be queried for support (by determining if a valid DSTATS is returned for the given special command), therefore any handler should issue a $FF command before sending a special command. 

## TCP Protocol SIO Commands

| Command | Description |
|---      |---          |
| 'A'     | [[N: SIO Command 'A' - Accept]] |

## UDP Protocol SIO Commands

| Command | Description |
|---      |---          
| 'D'     | [[N: SIO Command 'D' - Set UDP Destination]]
 

This list is very much in progress and is subject to change.

Note for Thom, command $FE needs to change to $2C!
