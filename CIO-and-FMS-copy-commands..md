Different FMSes handle the copy command differently, and thus we need to effectively parse the filenames being passed back and forth between the CIO and our driver so that things will work correctly.

DOS 2.0
=======

The C command has some interesting quirks:

* Filenames must be a maximum of 15 characters, including device spec. Anything longer and you get FILENAME TOO LONG.
* The IOCB read from is passed a filename buffer containing both filename paths with device specs, seperated by comma, e.g.

```
SELECT ITEM OR RETURN FOR MENU
C
COPY--FROM, TO?
D1:OKI92A,D2:OKI92A
```

Results in IOCB #1 being opened with a filename value of:
```
D1:OKI92A,D2:OKI92A
```

Indicating that we need to tokenize by the comma character and only parse the first part of the comma.

Source being E:
---------------
opening from E: is a special case in the DOS 2.0 FMS, the editor is not re-opened, and the existing IOCB #0 is used.

MYDOS 4.53
==========
MyDOS does not exhibit the quirks when using copy, it seems the buffer is tokenized by comma, and the source is opened on IOCB #1 with the first filename, with IOCB #2 opening with the second filename.

Source being E:
---------------

Source or destination not containing a filename (E:, P:, etc.), is passed to CIO as: e.g. "E:**", as an aside, MyDOS will open E: if specified on IOCB #7.

Destination devices with no filename
------------------------------------

If A device is specified as destination without a filename, the source filename will be concatenated. e.g.
```
Select Item (RETURN for menu):C
File source, destination?
D2:TEST,P:
```
IOCB #1 will have the following filename:
```
D1:TEST
```
IOCB #2 will have the following filename:
```
P:TEST
```
