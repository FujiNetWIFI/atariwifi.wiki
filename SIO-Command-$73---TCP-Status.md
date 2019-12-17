# TCP Status ($73) ['s'] 

## Description

Retrieve TCP socket status, namely the number of bytes available in the buffer. Use prior to a TCP Read call. 

The canonical destination for this call is DVSTAT, a 4 byte region of RAM intended to store additional status information.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $73 |
| DSTATS | $40 |
| DBUF | Pointer to a buffer to receive status, e.g. DVSTAT |
| DTIMLO | $0F |
| DBYT | 4 |
| DAUX1 | Not used. |
| DAUX2 | Not used. |

## Examples

### Atari BASIC

    7300 REM TCP STATUS
    7310 DCOMND=ASC('s')
    7320 DSTATS=64:REM WRITE FROM FUJINET
    7330 ADDR=746:ADDRH=INT(ADDR/256):ADDRL=ADDR-(ADDRH*256)
    7340 DBUFLO=ADDRL:DBUFHI=ADDRH
    7350 DTIMLO=15
    7360 DBYTLO=4:DBYTHI=0:REM 4 BYTES
    7370 DAUX1=0:DAUX2=0
    7380 GOSUB 8000:REM CALL SIO
    7390 RETURN
    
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

    /**
     * CIO Status call
     */
    
    #include <atari.h>
    #include <6502.h>
    #include "sio.h"
    
    extern unsigned char err;
    extern unsigned char ret;
    
    void _cio_status(void)
    {
      OS.dcb.ddevic=0x70; // Network adapter
      OS.dcb.dunit=1;
      OS.dcb.dcomnd='s';  // tcp status
      OS.dcb.dstats=0x40; // specify a read
      OS.dcb.dtimlo=0x1f; // Timeout
      OS.dcb.dbyt=4;
      OS.dcb.dbuf=&OS.dvstat; // A packet.
      OS.dcb.daux1=0;
      siov();
      err=OS.dcb.dstats;
    }
    
## See Also

* TCP Connect
* TCP Disconnect
* TCP Read
* TCP Write

