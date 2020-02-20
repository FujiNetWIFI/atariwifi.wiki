# TCP Connect ($63) ['c'] 

**This is now deprecated. It was initially used in tests/tcp, but is replaced by [[SIO Command $4E Network Open]]**

## Description

Establish a TCP connection to the named host and port, delimited by a colon, e.g. "WWW.GOOGLE.COM:80" 

Currently only one TCP connection is supported, see notes below on proposed change to support multiple sockets.

**Proposed Change: Make Aux1 be a socket slot #.**

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $63 |
| DSTATS | $80 |
| DBUF | Pointer to 256 byte buffer containing a NULL terminated string, hostname:port |
| DTIMLO | $0F |
| DBYT | 256 |
| DAUX1 | Not used in current implementation |
| DAUX2 | Not used in current implementation |

## Examples

### Atari BASIC

    7300 REM TCP CONNECT H$ IS HOSTNAME
    7301 H$="GOOGLE.COM:80"
    7310 DCOMND=ASC('c')
    7320 DSTATS=128:REM WRITE TO FUJINET
    7330 ADDR=ADR(H$):ADDRH=INT(ADDR/256):ADDRL=ADDR-(ADDRH*256)
    7340 DBUFLO=ADDRL:DBUFHI=ADDRH
    7350 DTIMLO=15
    7360 DBYTLO=0:DBYTHI=1:REM 256 BYTES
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

    unsigned char hostname[256]="WWW.GOOGLE.COM:80";
    
    // Establish TCP connection
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd='c';
    OS.dcb.dstats=0x80;
    OS.dcb.dbuf=&hostname;
    OS.dcb.dtimlo=0x0f;
    OS.dcb.dbyt=256;
    OS.dcb.daux=0;
    siov();

## See Also

* TCP Disconnect
* TCP Status
* TCP Read
* TCP Write
