# UDP Write ($D3) 

## Description

Writes a UDP packet containing the data pointed to by buffer, with length specified by both DBYT and DAUX1/DAUX2; to the address passed to UDP Connect. Therefore, UDP Connect must be issued, prior to sending a UDP Write command.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $D3 |
| DSTATS | $80 |
| DBUF | Pointer to buffer containing packet to transmit |
| DTIMLO | $0F |
| DBYT | The number of bytes of the packet to transmit |
| DAUX1 | The number of bytes of the packet to transmit (LO) |
| DAUX2 | The number of bytes of the packet to transmit (HI) |

## Examples

### Atari BASIC
    
    7300 REM UDP WRITE
    7310 DCOMND=211:REM $D3
    7320 DSTATS=128:REM WRITE TO FUJINET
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
    
    unsigned short dstPort=12345;
    unsigned char dstHost[256]="192.168.1.7";
    unsigned char testPacket[16]={0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 
                                  0x08, 0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F};
    
    
    // Set destination of packet
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xD4;
    OS.dcb.dstats=0x80;
    OS.dcb.dbuf=&dstHost;
    OS.dcb.dtimlo=0x0F;
    OS.dcb.dbyt=256; // Hostname buffer length
    OS.dcb.daux=256; // Hostname buffer length
    siov();

    // Transmit the packet
    OS.dcb.dcomnd=0xD3;
    OS.dcb.dstats=0x80;
    OS.dcb.dbuf=&testpkt;
    OS.dcb.dbyt=16; // Test packet is 16 bytes
    OS.dcb.daux=16; // Test packet is 16 bytes
    siov();
    
## See Also

Put other related command links here.
