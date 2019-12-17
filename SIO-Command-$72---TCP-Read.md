# TCP Read ($72) ['r'] 

## Description

Read bytes from a TCP socket into the desired buffer.

A TCP Status should be issued before the TCP read, to get the number of bytes available in the buffer

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $72 |
| DSTATS | $40 |
| DBUF | Pointer to the destnation buffer for the incoming packet |
| DTIMLO | $0F |
| DBYT | Number of bytes to fetch from TCP socket |
| DAUX1 | Number of bytes to fetch from TCP socket (LO) |
| DAUX2 | Number of bytes to fetch from TCP socket (HI) |

## Examples

### Atari BASIC

    7300 REM TCP READ
    7310 DCOMND=ASC('r')
    7320 DSTATS=64:REM WRITE FROM FUJINET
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
     * CIO Get call
     */
    
    #include <atari.h>
    #include <6502.h>
    #include "sio.h"
    
    extern unsigned char err;
    extern unsigned char ret;
    extern unsigned char packet[256];
    
    extern void _cio_status(void);
    
    unsigned char getlen;
    unsigned char* p;
    
    void _cio_get_chr(void)
    {
      if (getlen>0)
        {
          ret=*p++;
          getlen--;
        }
      else
        {
          err=136; // EOF
          ret=0;
        }
    }
    
    void _cio_get_rec(void) 
    {
      err=1;
    
      _cio_get_chr();
    
      if (err==136)
        return;
    
      if (ret==0x0D)
        {
          *p++;
          getlen--;
          ret=0x9B; // turn into EOL
        }
    }
    
    void _cio_get(void)
    {
    
      // If buffer is empty, get next buffer from esp
    
      if (getlen==0)
        {
          _cio_status(); // Returns available bytes in DVSTAT and DVSTAT+1
          getlen=OS.dvstat[0];
    
          if (getlen>0)
            {
              OS.dcb.ddevic=0x70;
              OS.dcb.dunit=1;
              OS.dcb.dcomnd='r';
              OS.dcb.dstats=0x40;
              OS.dcb.dtimlo=0x1f;
              OS.dcb.dbyt=getlen;
              OS.dcb.dbuf=&packet;
              OS.dcb.daux=getlen;
              siov();
              err=OS.dcb.dstats;
              p=&packet[0];
            }
        }
    
      switch(OS.ziocb.command)
        {
        case 0x05: // GETREC
          _cio_get_rec();
          break;
        case 0x07: // GETCHR
          _cio_get_chr();
          break;
        }
    
      OS.color2=getlen;
     
    }
        
## See Also

* TCP Connect
* TCP Disconnect
* TCP Write
* TCP Status
