# UDP Listen ($D0)

## Description

Open a port on ESP for listening for UDP packets on the port number specified by AUX1/AUX2. This must be done before any UDP traffic can be sent or received.

* DAUX1 - Port # LOW
* DAUX2 - Port # HIGH

Since the port # is sent in the AUX1/AUX2, no data frame is needed; therefore DSTATS=$00.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $D0 |
| DSTATS | 0x00 |
| DBUF | Not used, can be NULL |
| DTIMLO | 0x0F | 
| DBYT | 0 |
| DAUX1 | Port # LOW |
| DAUX2 | Port # HIGH |

## Examples

## Atari BASIC

    7000 REM BEGIN UDP
    7010 DCOMND=208:REM $D0
    7020 DSTATS=0:REM NO IN OR OUT
    7030 DBUFLO=0:DBUFHI=0
    7040 DTIMLO=15
    7050 DBYTLO=0:DBYTHI=0
    7060 DAUX2=INT(PORT/256)
    7070 DAUX1=PORT-(DAUX2*256)
    7080 GOSUB 8000:REM CALL SIO
    7090 RETURN
    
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

## CC65

    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xD0;
    OS.dcb.dstats=0x00;
    OS.dcb.dbuf=NULL;
    OS.dcb.dtimlo=0x0F;
    OS.dcb.daux=port;
    siov();

## See Also

* UDP Connect
* UDP Read
* UDP Write
* UDP Status


