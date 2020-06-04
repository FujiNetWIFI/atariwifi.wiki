To facilitate network functionality on #FujiNet, an N: Device has been created. It provides an easy way to access a variety of network protocols, including:

* TCP
* UDP
* FTP
* HTTP
* TNFS

For protocols that support file-system operations (such as HTTP, FTP, and TNFS) the N: device provides operations to read and write files stored on file-systems exposed by these protocols.

## Loading The N: Device

To use the N: Device, it must be loaded into memory. This is provided by the NDEV.COM handler program on the fnc-tools disk, is typically loaded into memory at boot, renamed to a file like AUTORUN.SYS, on DOS 2.5 or DOS XL, AUTORUN.AR0 on MyDOS, AUTORUN.AU0 on XDOS or LiteDOS, etc.

Once loaded, a banner is shown, and the handler is positioned into memory directly at MEMLO, altering it to protect it during use. The handler also protects itself so that it is re-initialized at reset. The banner is re-shown at reset to indicate that it is still available.

```
#FUJINET READY
```

## Smoke Testing the N: device

The N: Device operation can quickly be verified by loading a piece of software, from BASIC:

```
#FUJINET READY 

READY
RUN"N:HTTP://ATARI-APPS.IRATA.ONLINE/BLACKJACK.BAS"
```

If everything is working as it should be, you should see a game of Blackjack running.

If you instead see:

```
ERROR-    138
```

Please check to make sure your FujiNet is working correctly elsewhere.

If you see:

```
ERROR-   21
```

or another error, please let one of the #FujiNet team know.

## The N: Devicespec

At the heart of the N: device, is the N: devicespec. Like devicespecs for other devices, this specifies a path to a particular resource, in this context, on a network. It consists of the following syntax:

```
N[x]:<PROTO>://<PATH>[:PORT]/
```

The parts in <> are required, the parts in [] are optional.

In addition, the N: device has the concept of a "current directory" or "prefix" which can be specified by the user to automatically be pre-pended to the user's input. This can save a significant amount of typing for long protocol addresses.
For example, The prefix for N: could be set to HTTP://ATARI-APPS.IRATA.ONLINE/, and when the user attempts to retrieve N:BURIEDBU.COM, the #FujiNet will automatically resolve the devicespec to: N:HTTP://ATARI-APPS.IRATA.ONLINE/BURIEDBU.COM. The NCD tool, as documented later, can be used to set this value. 

In detail:

* x = a unit number. There are 4 network devices, N1: to N4: if a number isn't specified, unit 1 is assumed.
* <PROTO> = a Network protocol, currently, the following protocols are supported:
** TCP
** UDP
** HTTP
** FTP
** TNFS
* <PATH>, A unique way to identify a network resource, dependent on the protocol chosen. Please read below to see what values are valid for the desired protocol.
* [port], a number from 1-65535 specifying the desired network port for a protocol. This is used when the default network port for a protocol isn't what's desired.

## Protocols

The purpose of the N: device is to make it possible for the Atari computer to talk various protocols, by using the #FujiNet to provide an I/O channel that the Atari can understand. Since there are many different network protocols in use on the Internet, the goal here is to provide as many of these as possible so that the Atari can easily talk to a wide variety of hosts on the network.

The most basic of these are the TCP and UDP protocols, which provide the lowest level form of communication possible on TCP/IP, while other protocols try to help take care of mundane details, to either abstract them for filesystem use, or to make them easier for which to target programs.

What follows is a short description of each protocol, and the devicespecs used.

**Note:** The N: devicespecs resemble URI's used in protocols like HTTP, and in fact that is precisely what they are. It was decided that this was the best way to accomodate the parameters of a wide variety of protocols in a very efficient manner.

### TCP

This protocol can be used to open up a connection to a TCP socket specified by host and port. This can be used, for example, to initiate TELNET or raw terminal connections, as well as talk to services running on TCP ports on which a protocol abstraction does not exist, yet.

TCP (Transmission Control Protocol) connections are stream oriented, the TCP/IP network does all of the hard work of ensuring that data sent via this method arrives from one host to another not only reliably, but also in the correct order.

**Note:** Due to a limitation in the ESP32, there can be a maximum of 4 simultaneous TCP connections. If too many TCP connections are attempted to be open, an error will result.

#### Client 

The format of a TCP devicespec is:

```
N[x]:TCP://<HOST>[:PORT]//
```

Where:
* <HOST> is a host name or IPv4 address.
* [:PORT] is the port number to use. 23 is used as the port number (corresponding to TELNET) if not specified.

Examples:

To connect to address 192.168.1.1 port 1234, use:

```
N:TCP://192.168.1.1:1234/
```

#### Server

If a server, or listening connection is desired, use the following devicespec form:

```
N:TCP://:<PORT>/
``` 

This will open a listening socket that will allow incoming connections. To properly utilize, you must issue an ACCEPT command (XIO 41) to indicate that the waiting client should be attached to the N: device. 

Example:

To listen for a TCP connection on port 6502:

```
N:TCP://:6502/
```
### UDP

UDP protocol connections are datagram, or packet oriented, and have none of the conveniences of TCP built in, but they do have the advantage that they can be sent efficiently to many different destinations, so long as the program using them takes care to understand that the data may not arrive, or may arrive out of order. This makes UDP very advantageous for programs like games, that send small bits of information to many participants.

#### Client 

The format of a UDP devicespec is:

```
N[x]:UDP://<HOST>[:PORT]//
```

Where:
* <HOST> is a host name or IPv4 address.
* [:PORT] is the port number to use. 6502 is used as the port number, if not specified.

#### Server

If a server, or listening connection is desired, use the following devicespec form:

```
N:UDP://:<PORT>/
``` 

Since UDP doesn't explicitly make a connection to another host, the destination address of the last received packet is persisted, and is used for any output.

### HTTP/HTTPS

With this protocol, #Fujinet can utilize most of the common HTTP operations such as GET, POST, PUT, and DELETE. This means that the Atari can, through the N: device, read or even write files stored on a web server.

If HTTPS is specified, then an encrypted TLS (nee SSL) connection is negotiated. This allows the Atari to communicate with secure web sites and services.

The form of an HTTP or HTTPS devicespec is:

```
N[x]:<HTTP|HTTPS>://[username:password@]<PATH>[:PORT]/[?queryvar=queryvalue&...]
```

HTTP queries are supported, and username and password can be passed in the URL (which will cause some form of HTTP authentication to be performed.)

Example:

To retrieve the file BURIEDBU.COM from HTTP host ATARI-APPS.IRATA.ONLINE, use the following devicespec:

```
N:HTTP://ATARI-APPS.IRATA.ONLINE/BURIEDBU.COM
```
