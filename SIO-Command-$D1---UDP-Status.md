# UDP Status ($D1)

## Description

Determine if a packet is available to be read. This calls UDP.parsePacket() on the UDP, and therefore must be called before a UDP read is attempted. 

Any subsequent calls to UDP Status will erase the pending packet to be read, so for best practice, issue a UDP Read after status.

The AUX1 parameter determines what is ultimately returned in the resulting 4 byte status packet.

* If AUX1=0, then return the number of bytes in the pending packet to be read.

| Offset | Description               |
|---     |---                        |
| 0      | # of bytes in packet LOW  |
| 1      | # of bytes in packet HIGH |

Due to limitations on UDP being routed through a network, this pending byte length is typically 512 bytes or less.

* If AUX1=1, then return the remote IP address of the pending packet, as four seperate bytes.

| Offset | Description         |
|---     |---                  |
| 0      | IP Address quad 1   |
| 1      | IP Address quad 2   |
| 2      | IP Address quad 3   |
| 3      | IP Address quad 4   |

* If AUX1=2, then return the remote port of the pending packet (1-65535), as two bytes, with bytes 3 and 4 being 0

| Offset | Description         |
|---     |---                  |
| 0      | Port LOW            |
| 1      | Port HIGH           |

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $D1 |
| DSTATS | $40 |
| DBUF | Buffer pointing to 4 bytes to contain status |
| DTIMLO | $0F |
| DBYT | $04 |
| DAUX1 | $00 - Parse and return packet data - $01 Return IP address - $02 Return port # |
| DAUX2 | Not used. |

## Examples

### Atari BASIC

    7100 REM GET UDP STATUS
    7110 DCOMND=209:REM $D1
    7120 DSTATS=64:REM READ FROM FUJINET
    7130 DBUFLO=234:DBUFHI=2:REM DVSTAT
    7140 DTIMLO=15
    7150 DBYTLO=4:DBYTHI=0:REM 4 BYTES
    7160 DAUX2=0:REM SET DAUX1 BEFORE CALLING
    7170 GOSUB 8000:REM CALL SIO
    7180 RETURN
    
    8000 REM DO SIO CALL
    8010 DCB=768
    8020 DDEVIC=112:REM $70
    8030 DUNIT=1:REM STILL $70
    8040 POKE DCB,DDEVIC
    8041 POKE DCB+1,DUNIT
    8042 POKE DCB+2,DCOMND
    8043 POKE DCB+3,DSTATS
    8044 POKE DCB+4,DBUFLO
    8045 POKE DCB+5,DBUFHI
    8046 POKE DCB+6,DTIMLO
    8047 POKE DCB+7,DRESVD
    8048 POKE DCB+8,DBYTLO
    8049 POKE DCB+9,DBYTHI
    8050 POKE DCB+10,DAUX1
    8051 POKE DCB+11,DAUX2
    8060 X=USR(ADR("h Yd`")):REM JSR SIOV
    8070 RETURN

### CC65
    unsigned short packetLen[2]; // makes this easy
    unsigned char remoteIP[4];
    unsigned short remotePort[2]; // again, same reason.
    
    // Parse next packet and return length.
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xD1;
    OS.dcb.dstats=0x40;
    OS.dcb.dbuf=&packetlen; // packetlen[0] contains length.
    OS.dcb.dtimlo=0x0f;
    OS.dcb.dbyt=4;
    OS.dcb.daux=0; // Parse/return length
    siov();
    
    // Return remote IP
    OS.dcb.dstats=0x40; // because DSTATS gets re-used on return.
    OS.dcb.dbuf=&remoteIP; // packetlen[0] contains length.
    OS.dcb.daux=1; // Parse/return length
    siov(); 
    
    // Return remote port
    OS.dcb.dstats=0x40; // Again, same reason
    OS.dcb.dbuf=&remotePort; // remotePort[0] contains port.
    OS.dcb.daux=2; // Return remote port
    siov();
   
## See Also

* UDP Listen
* UDP Read
* UDP Write
* UDP Connect


