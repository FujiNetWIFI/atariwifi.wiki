# UDP Read ($D2)

## Description

Once a packet has been parsed by UDP Status (aux1=0), then this command will read the contents of that packet into the buffer of your choice. AUX1/AUX2 form a 16-bit value specifying length, which, for practical purposes of routable traffic, **should not exceed 512 bytes.**

**The length specified in AUX1/AUX2 should match the preceding UDP Status call. Otherwise, you may read the incorrect number of bytes into SIO, and cause an SIO error.**

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01|
| DCOMND | $D2 |
| DSTATS | $40 |
| DBUF | Pointer to byte array to contain packet |
| DTIMLO | $0F |
| DBYT | # of bytes returned by last UDP Status call |
| DAUX1 | # of bytes returned by last UDP Status call (LO) |
| DAUX2 | # of bytes returned by last UDP Status call (HI) |

## Examples

### Atari BASIC
    
    7200 REM UDP READ
    7210 DCOMND=210:REM $D2
    7220 DSTATS=64:REM READ FROM FUJINET
    7230 ADDR=ADR(BUF$):ADDRH=INT(ADDR/256):ADDRL=ADDR-(ADDRH*256)
    7240 DBUFLO=ADDRL:DBUFHI=ADDRH
    7250 DTIMLO=15
    7260 DBYTLO=32:DBYTHI=0:REM 32 BYTES
    7270 DAUX1=32:DAUX2=0:REM 32 BYTES
    7280 GOSUB 8000:REM CALL SIO
    7290 RETURN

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
    
    unsigned short pktlen[2]; // make it easy.
    
    // Check UDP status
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xD1;
    OS.dcb.dstats=0x40;
    OS.dcb.dbuf=&pktlen; // pktlen[0] contains length
    OS.dcb.dtimlo=0x0F;
    OS.dcb.dbyt=4;
    OS.dcb.daux=0;
    siov();
    
    if (pktlen[0]>0) // we got a packet, read it.
    {
        OS.dcb.dcomnd=0xD2;
        OS.dcb.dstats=0x40;
        OS.dcb.dbuf=&packet_data;
        OS.dcb.dbyt=pktlen[0]; // packet length
        OS.dcb.daux=pktlen[0]; // packet length
        siov();
    }

## See Also

* UDP Listen
* UDP Status
* UDP Write
* UDP Connect
