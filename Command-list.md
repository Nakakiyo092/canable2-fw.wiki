# Summary table

```
CMD | SUPPORT | SYNTAX                 | DESCRIPTION
----------------------------------------------------------------------------------------------------
'S' |   YES   |   Sn[CR]               | Setup with CAN nominal bit-rates where n is 0-8.
    |         |                        | S0 10Kbps          S3 100Kbps         S6 500Kbps
    |         |                        | S1 20Kbps          S4 125Kbps         S7 800Kbps
    |         |                        | S2 50Kbps          S5 250Kbps         S8 1Mbps
's' |   YES+  |   sDDXXYYZZ[CR]        | Setup CAN bit-rates and bit-timing,
    |         |                        | where DD, XX, YY and ZZ are hex values.
'Y' |   YES+  |   Yn[CR]               | Setup with CAN data bit-rates where n is 0-2, 4, 5, 8.
    |         |                        | Y0 500Kbps         Y3 3Mbps (N/A)     Y6 6Mbps (N/A)
    |         |                        | Y1 1Mbps           Y4 4Mbps           Y7 7Mbps (N/A)
    |         |                        | Y2 2Mbps           Y5 5Mbps           Y8 8Mbps
'y' |   YES+  |   yDDXXYYZZ[CR]        | Setup CAN bit-rates and bit-timing,
    |         |                        | where DD, XX, YY and ZZ are hex values.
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
'f' |   YES+  |   f[CR]                | Read Detailed Status.
'X' |    -    |   Xn[CR]               | Sets Auto Poll/Send ON/OFF for received frames.
'W' |   YES   |   Wn[CR]               | Filter mode setting.
    |         |                        | W0 Dual filter mode (N/A)
    |         |                        | W1 Single filter mode (N/A)
    |    +    |                        | W2 Simple filter mode
'M' |   YES   |   Mxxxxxxxx[CR]        | Sets Acceptance Code Register (ACn Register).
'm' |   YES   |   mxxxxxxxx[CR]        | Sets Acceptance Mask Register (AMn Register).
'U' |    -    |   Un[CR]               | Setup UART with a new baud rate where n is 0-6.
'V' |   YES   |   V[CR]                | Get software and hardware version information.
'v' |   YES+  |   v[CR]                | Get detailed version information.
'I' |   YES+  |   I[CR]                | Get CAN controller information.
'i' |   YES+  |   i[CR]                | Get detailed CAN controller information.
'N' |   YES   |   N[CR]                | Get Serial number of the hardware.
    |    +    |   NXXXX[CR]            | Set Serial number of the hardware to XXXX,
    |         |                        | where the new serial number XXXX a hex value.
'Z' |   YES   |   Zn[CR]               | Sets Time Stamp ON/OFF for received frames only.
    |         |                        | The time stamp setting is stored in NVM by Q command.
    |         |                        | The Z command itself does not write NVM.
    |         |                        | Z0 No timestamp
    |         |                        | Z1 Millisecond timestamp
    |    +    |                        | Z2 Microsecond timestamp
'z' |   YES+  |   zXYZZ[CR]            | Set reporting mechanism
    |         |                        | where X, Y and ZZ are hex values.
'Q' |   YES   |   Qn[CR]               | Auto Startup feature (from power on). 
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



# Available ASCII commands


## Sn[CR]
Same as CAN232


## sDDXXYYZZ[CR]

Setup CANFD bit-rates and bit-timing for nominal phase, where DD, XX, YY and ZZ are hex values.
This command is only active if the CAN channel is closed.

- DD    Prescaler value in hex (1 - 255)
- XX    Time seg1 value in hex (1 - 255)
- YY    Time seg2 value in hex (1 - 128)
- ZZ    Sync jump width value in hex (1 - 128)

### Example:
- s01010101[CR]

Setup CANFD nominal phase to TODO.

### Return:
CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## Yn[CR]

Setup CANFD bit-rates for data phase, where n is 0-8.
This command is only active if the CAN channel is closed.

- Y0    500Kbps
- Y1    1Mbps
- Y4    4Mbps
- Y2    2Mbps
- Y5    5Mbps
- Y8    8Mbps

### Example:
- Y2[CR]

Setup CANFD data phase to 2Mbps.

### Return:
CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## yDDXXYYZZ[CR]

Setup CANFD bit-rates and bit-timing for data phase, where DD, XX, YY and ZZ are hex values.
This command is only active if the CAN channel is closed.

- DD    Prescaler value in hex (1 - 32)
- XX    Time seg1 value in hex (1 - 32)
- YY    Time seg2 value in hex (1 - 16)
- ZZ    Sync jump width value in hex (1 - 16)


### Example:
- y01010101[CR]

Setup CANFD data phase to TODO.

### Return:
CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## O[CR]

Same as CAN232

### Example:
- O[CR]

Open the channel, green LED is turned OFF.


## L[CR]

Same as CAN232

### Example:
- L[CR]

Open the channel, green LED is turned OFF.


## C[CR]

Same as CAN232

### Example:
- C[CR]

Close the channel, green LED is turned ON.


## rIIILDD...[CR]

Same as CAN232


## RIIIIIIILDD...[CR]

Same as CAN232


## tIIILDD...[CR]

Same as CAN232


## TIIIIIIILDD...[CR]

Same as CAN232


## dIIILDD...[CR]

Transmit a standard CAN FD frame with BRS off.


## DIIIIIIILDD...[CR]

Transmit a extended CAN FD frame with BRS off.


## bIIILDD...[CR]

Transmit a standard CAN FD frame with BRS on.


## BIIIIIIILDD...[CR]

Transmit a extended CAN FD frame with BRS on.


## F[CR]

Same as CAN232

- Bit 0: Sets when CAN Tx buffer overflows.
- Bit 1: Sets when CAN Rx buffer overflows.
- Bit 2: Sets when a CAN error counter reaches warning level.
- Bit 3: Sets when CAN frame is lost in the driver side.
- Bit 4: Not supported.
- Bit 5: Sets when a CAN error counter reaches error passive level.
- Bit 6: Not supported.
- Bit 7: Sets when a CAN error counter increments.

All flags are cleared by `O` or `F` command.
Any stored error flag will turn both green and blue LED to constant on.


## f[CR]

Read detailed status.
This command is only active if the CAN channel is open.

### Example:
- `f[CR]`

Read detailed status.

### Returns:
`f:`, `<Some thing>=<Some value>` style information(s) and CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## Wn[CR]

Set filter mode.
See acceptance filter for details.

- `W0[CR]`: Dual filter mode (not supported)
- `W1[CR]`: Single filter mode (not supported)
- `W2[CR]`: Simple filter mode (default)


## MXXXXXXXX[CR]

Same as CAN232
See acceptance filter for details.


## mXXXXXXXX[CR]

Same as CAN232
See acceptance filter for details.


## V[CR]

Same as CAN232


## v[CR]

Get detailed version information.
This command is active always.

### Example:
- `v[CR]`

Get detailed version information.

### Returns:
`v:`, `<Some thing>=<Some value>` style information(s) and CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## I[CR]

Get CAN controller information.
This command is active always.

### Example:
- `I[CR]`

Get detailed CAN controller information.

### Returns:
`IXYZZ` and CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR, where X is 

- `X`: Protocol (2 = ISO-CANFD)
- `Y`: Reserved
- `ZZ`: CAN clock in hex value (MHz)


## i[CR]

Get detailed CAN controller information.
This command is active always.

### Example:
- `i[CR]`

Get detailed CAN controller information.

### Returns:
`i:`, `<Some thing>=<Some value>` style information(s) and CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## N[CR]

Get or set serial number of the device.

### Example 1:
- `N[CR]`

Get serial number.
This command is active always.

### Returns 1:
`N`, 4 bytes serial number and CR (Ascii 13) for OK (ex. `NA123[CR]`) or BELL (Ascii 7) for ERROR.

### Example 2:
- `NA123[CR]`

Set serial number to `A123`.
Digits 1-9 and letters A-F can be used for serial number.

### Returns 2:
CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## Z[CR]

Sets timestamp on/off for received frames only.

- `Z0`: Timestamp off
- `Z1`: Milli second timestamp (Reset to 0 at maximum 0xEA60 ms = 60,000 ms)
- `Z2`: Micro second timestamp (Reset to 0 at maximum 0xFFFFFFFF us ~ 1 hour)

### Example 1:
- `Z0[CR]`

Turn off the time stamp feature (default).

### Example 2:
- `Z2[CR]`

Turn on the micro second time stamp feature (default).
Four bytes time stamp (MAX: 0xFFFFFFFF) is attached behind data bytes of the frame.

### Returns:
CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## zXYZZ[CR]

Setup the reporting mechanism.

- `X`: Time stamp mode corresponding to `Z` command.
- `Y`: Reserved
- `ZZ`: bit4 - ESI, bit1 - Tx event, bit0 - Rx frame

### Example 1:
- `z0001[CR]`

Turn on Rx frame reporting without time stamp or ESI (default).

### Example 2:
- `z1012[CR]`

Turn on Tx event with milli second time stamp and ESI.
ESI bit is placed behind time stamp and `0` is used for error active and `1` for error passive.
No Rx frame is reported in this setting.


### Returns:
CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## Q[CR]

Same as CAN232

### Note:
Settings for bit-rates (`S`, `s`, `Y` and `y`), filter (`W`, `M` and `m`) and report (`Z` and `z`) is recorded in non-volatile memory and automatically applied on every power on.


