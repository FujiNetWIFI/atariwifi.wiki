# Description

This closes a server listening socket, previously opened by an OPEN command with aux2=1. This command can be called on a closed IOCB socket.

**NOTE:** Issuing a CLOSE command will NOT close this socket, so this command must be used.

## Parameters

* Only the IOCB is needed, no other parameters are used.

## Returns

* Typically 1 on success.

## Examples

### BASIC

The following will close any server socket previously opened on IOCB #1

    XIO 117,#1,0,0,"N:"

