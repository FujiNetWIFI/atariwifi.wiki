# UDP Connect ($D4)

## Description

Used to specify the destination of UDP Write commands. Since UDP is connectionless, "connect" is only meant as a way to make it easier to understand. It merely sets an internal variable on the ESP, ultimately used by UDP Write.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $D4 |
| DSTATS | $80 |
| DBUF | Buffer containing hostname as NUL terminated string |
| DTIMLO | $0F |
| DBYT | # of bytes in hostname buffer |
| DAUX1 | # of bytes in hostname buffer |
| DAUX2 | "  "                              |

## Examples

### Atari BASIC

    7400 REM UDP CONNECT
    7410 DCOMND=212:REM $D4
    7420 DSTATS=128:REM WRITE TO FUJINET
    7430 ADDR=ADR(H$):ADDRH=INT(ADDR/256):ADDRL=ADDR-(ADDRH*256)
    7440 DBUFLO=ADDRL:DBUFHI=ADDRH
    7450 DTIMLO=15
    7460 DBYTLO=64:DBYTHI=0:REM 64  BYTES
    7470 DAUX1=0:DAUX2=0
    7480 GOSUB 8000:REM CALL SIO
    7490 RETURN
    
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
    
    unsigned char hostname[256];

    // Set UDP destination
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xD4;
    OS.dcb.dstats=0x80;
    OS.dcb.dbuf=&hostname;
    OS.dcb.dtimlo=0x0F;
    OS.dcb.dbyt=256; // Hostname buffer length
    OS.dcb.daux=256; // Hostname buffer length
    
## See Also

* UDP Listen
* UDP Status
* UDP Read
* UDP Write

