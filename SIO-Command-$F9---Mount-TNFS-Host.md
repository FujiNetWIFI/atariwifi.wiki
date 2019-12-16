# Mount TNFS Host ($F9)

## Description

Mounts a TNFS host, which connects to the TNFS server. Server returns a Session ID which is stored internally on the ESP. A Slot number is given in DAUX1.

**If Host name is already mounted in an available slot, then the existing session ID is used, internally, and a TNFS mount request is not sent.**

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $F9 |
| DSTATS | $80 |
| DBUF | 256 byte buffer containing hostname |
| DTIMLO | $0F |
| DBYT | 256 |
| DAUX1 | 0 |
| DAUX2 | 0 |

## Examples

### CC65

unsigned char hostname[256];

    // Mount host
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xF9;
    OS.dcb.dstats=0x80;
    OS.dcb.dbuf=&hostname;
    OS.dcb.dtimlo=0x0f;
    OS.dcb.dbyt=256;
    OS.dcb.daux=0;
    siov();

## See Also

* Unmount TNFS Host

