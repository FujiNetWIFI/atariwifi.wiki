# TCP Write ($77) ['w'] 

## Description

Write the contents of buffer pointed by DBUF to the currently selected TCP socket. DBYT and DAUX1 specify the number of bytes to write to the socket.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $77 |
| DSTATS | $80 |
| DBUF | A pointer to the contents of buffer to send over socket, should be at least as large as the requested length. |
| DTIMLO | $0F |
| DBYT | # of bytes to write to socket (LO/HI) |
| DAUX1 | # of bytes to write to socket (LO) |
| DAUX2 | # of bytes to write to socket (HI) |

## Examples

### Atari BASIC

    7300 REM TCP WRITE
    7310 DCOMND=ASC('w')
    7320 DSTATS=128:REM WRITE FROM FUJINET
    7330 ADDR=ADR(BUF$):ADDRH=INT(ADDR/256):ADDRL=ADDR-(ADDRH*256)
    7340 DBUFLO=ADDRL:DBUFHI=ADDRH
    7350 DTIMLO=15
    7360 DBYTLO=32:DBYTHI=0:REM 32 BYTES
    7370 DAUX1=32:DAUX2=0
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
     * CIO Put call 
     */
    
    #include <atari.h>
    #include <6502.h>
    #include <string.h>
    #include "sio.h"
    
    extern unsigned char err;
    extern unsigned char ret;
    extern unsigned char packet[256];
    
    unsigned char putlen;
    
    void _cio_put_flush(void)
    {
      OS.dcb.ddevic=0x70; // Network adapter
      OS.dcb.dunit=1;
      OS.dcb.dcomnd='w';  // write tcp string
      OS.dcb.dstats=0x80; // specify a write
      OS.dcb.dtimlo=0x1f; // Timeout
      OS.dcb.dbyt=putlen;
      OS.dcb.dbuf=&packet; // A packet.
      OS.dcb.daux1=putlen;
      siov();
      err=OS.dcb.dstats;
      putlen=0;
    }
    
        
    void _cio_put(void)
    {
      if (ret!=0x9b)
        packet[putlen++]=ret;
      else
        {
          packet[putlen++]=ret;
          _cio_put_flush();
          memset(&packet,0,sizeof(packet));
        }
      err=1;
    }

## See Also

Put other related command links here.
