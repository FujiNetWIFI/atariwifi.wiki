# Read TNFS Directory ($F6)

## Description

Retrieve the next TNFS directory Entry text and place into buffer. AUX1 can be used to specify a maximum length to retrieve, which is subsequently truncated by the ESP. This is useful for making read commands more efficient for display, and using a subsequent TNFS Directory Open/TNFS Directory Read to get the full 256 character filename for mounting.

AUX2 meanwhile, contains the requested host slot in which to read the directory entry, this is required because file descriptor numbers are not guaranteed to be mutually exclusive.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $F6 |
| DSTATS | $40 |
| DBUF | Buffer to contain the directory entry 0-255 bytes |
| DTIMLO | # of seconds before timeout |
| DBYT | # of bytes to return in directory entry |
| DAUX1 | size of directory entry, complementing DBYT |
| DAUX2 | requested host slot |

## Returns

NUL terminated string with directory entry. or first byte contains 0x7F if no more entries.

## Examples

### CC65

    unsigned char num_entries=0;
    unsigned char path[36];

    // loop and read dir
    while ((path[0]!=0x7F))
      {
        memset(path,0,sizeof(path));
        path[0]=0x7f;
        OS.dcb.ddevic=0x70;
        OS.dcb.dunit=1;
        OS.dcb.dcomnd=0xF6;
        OS.dcb.dstats=0x40;
        OS.dcb.dbuf=&path;
        OS.dcb.dtimlo=0x0F;
        OS.dcb.dbyt=36;
        OS.dcb.daux=36;
        siov();
    
        if (path[0]=='.')
          continue;
        else if (path[0]==0x7F)
          break;
        else
          {
            strcpy(files[num_entries],path);
            screen_puts(0,num_entries+2,path);
            num_entries++;
          }
      }

## See Also

* TNFS Open Directory
* TNFS Close Directory
