```
CMD | SUPPORT | SYNTAX                 | DESCRIPTION
----------------------------------------------------------------------------------------------------
'S' |   YES   |   Sn[CR]               | Setup with CAN nominal bit-rates where n is 0-8.
    |         |                        | S0 10Kbps          S3 100Kbps         S6 500Kbps
    |         |                        | S1 20Kbps          S4 125Kbps         S7 800Kbps
    |         |                        | S2 50Kbps          S5 250Kbps         S8 1Mbps
's' |   TODO  |   sDDXXYYZZ[CR]        | Setup CAN bit-rates and bit-timing,
    |         |                        | where DD, XX, YY and ZZ is a hex value.
'Y' |   YES+  |   Yn[CR]               | Setup with CAN data bit-rates where n is 0-2, 4, 5, 8.
    |         |                        | Y0 500Kbps         Y3 3Mbps (N/A)     Y6 6Mbps (N/A)
    |         |                        | Y1 1Mbps           Y4 4Mbps           Y7 7Mbps (N/A)
    |         |                        | Y2 2Mbps           Y5 5Mbps           Y8 8Mbps
'y' |   TODO  |   yDDXXYYZZ[CR]        | Setup CAN bit-rates and bit-timing,
    |         |                        | where DD, XX, YY and ZZ is a hex value.
'O' |   YES   |   O[CR]                | Open the CAN channel in normal mode.
    |         |                        | Both sending & receiving are enabled.
'L' |   YES   |   L[CR]                | Open the CAN channel in listen only mode.
    |         |                        | Only receiving is enabled.
'C' |   YES   |   C[CR]                | Close the CAN channel.
'r' |   YES   |   rIIIL[CR]            | Transmit an standard (11bit) remote frame.
'R' |   YES   |   RIIIIIIIIL[CR]       | Transmit an extended (29bit) remote frame.
't' |   YES   |   tIIILDD...[CR]       | Transmit a standard (11bit) classical data frame.
'T' |   YES   |   TIIIIIIIILDD...[CR]  | Transmit an extended (29bit) classical data frame.
'd' |   YES+  |   dIIILDD...[CR]       | Transmit a standard (11bit) CAN FD data frame with BRS.
'D' |   YES+  |   DIIIIIIIILDD...[CR]  | Transmit an extended (29bit) CAN FD data frame with BRS.
'b' |   YES+  |   bIIILDD...[CR]       | Transmit a standard (11bit) CAN FD data frame without BRS.
'B' |   YES+  |   BIIIIIIIILDD...[CR]  | Transmit an extended (29bit) CAN FD data frame without BRS.
'P' |    -    |   P[CR]                | Poll incoming FIFO for CAN frames (single poll).
'A' |    -    |   A[CR]                | Polls incoming FIFO for CAN frames (all pending frames).
'F' |   YES   |   F[CR]                | Read Status Flags.
'X' |    -    |   Xn[CR]               | Sets Auto Poll/Send ON/OFF for received frames.
'W' |   TODO  |   Wn[CR]               | Filter mode setting.
'M' |   TODO  |   Mxxxxxxxx[CR]        | Sets Acceptance Code Register (ACn Register of SJA1000).
'm' |   TODO  |   mxxxxxxxx[CR]        | Sets Acceptance Mask Register (AMn Register of SJA1000).
'U' |    -    |   Un[CR]               | Setup UART with a new baud rate where n is 0-6.
'V' |   YES+  |   V[CR]                | Get software version information.
'N' |   YES   |   N[CR]                | Get Serial number of the hardware.
    |    +    |   NXXXX[CR]            | Set Serial number of the hardware to XXXX,
    |         |                        | where the new serial number XXXX a hex value.
'Z' |   YES   |   Zn[CR]               | Sets Time Stamp ON/OFF for received frames only.
    |         |                        | The time stamp setting is stored in NVM by Q command.
    |         |                        | The Z command itself does not write NVM.
    |         |                        | Z0 No timestamp
    |         |                        | Z1 Millisecond timestamp
    |         |                        | Z2 Reserved
'Q' |   TODO  |   Qn[CR]               | Auto Startup feature (from power on). 
    |         |                        | Q0 Auto startup off
    |         |                        | Q1 Auto startup in normal mode
    |         |                        | Q2 Auto startup in listen only mode
```
Where `II...`, `L` and `DD...` stands for (expressed in hexadecimal):
- `II...`: CAN ID
- `L`: DLC
- `DD...`: Data byte(s)

DLC (Data length code):
- `0-8`: Same as data length
- `9`: Length = 12
- `A`: Length = 16
- `B`: Length = 20
- `C`: Length = 24
- `D`: Length = 32
- `E`: Length = 48
- `F`: Length = 64
