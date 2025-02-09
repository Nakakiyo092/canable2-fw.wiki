# Summary table

```
----------------------------------------------------------------------------------------------------
CMD | SUPPORT | SYNTAX                 | DESCRIPTION
----------------------------------------------------------------------------------------------------
'S' |   YES   |   Sn[CR]               | Setup with CANFD nominal bit rate where n is 0-8.
    |         |                        | S0 10Kbps          S3 100Kbps         S6 500Kbps
    |         |                        | S1 20Kbps          S4 125Kbps         S7 800Kbps
    |         |                        | S2 50Kbps          S5 250Kbps         S8 1Mbps
's' |   YES+  |   sddxxyyzz[CR]        | Setup CANFD nominal bit rate and bit timing,
    |         |                        | where dd, xx, yy and zz are hex values.
'Y' |   YES+  |   Yn[CR]               | Setup with CANFD data bit rate where n is 0-2, 4, 5, 8.
    |         |                        | Y0 500Kbps         Y3 3Mbps (N/A)     Y6 6Mbps (N/A)
    |         |                        | Y1 1Mbps           Y4 4Mbps           Y7 7Mbps (N/A)
    |         |                        | Y2 2Mbps           Y5 5Mbps           Y8 8Mbps
'y' |   YES+  |   yddxxyyzz[CR]        | Setup CANFD data bit rate and bit timing,
    |         |                        | where dd, xx, yy and zz are hex values.
'O' |   YES   |   O[CR]                | Open the CANFD channel in normal mode.
    |         |                        | Both sending & receiving are enabled.
'L' |   YES   |   L[CR]                | Open the CANFD channel in listen only mode.
    |         |                        | Only receiving is enabled.
'C' |   YES   |   C[CR]                | Close the CANFD channel.
'r' |   YES   |   riiil[CR]            | Transmit a base remote frame.
'R' |   YES   |   Riiiiiiiil[CR]       | Transmit an extended remote frame.
't' |   YES   |   tiiildd...[CR]       | Transmit a classical base data frame.
'T' |   YES   |   Tiiiiiiiildd...[CR]  | Transmit a classical extended data frame.
'd' |   YES+  |   diiildd...[CR]       | Transmit a FD base data frame without bit rate switch.
'D' |   YES+  |   Diiiiiiiildd...[CR]  | Transmit a FD extended data frame without bit rate switch.
'b' |   YES+  |   biiildd...[CR]       | Transmit a FD base data frame with bit rate switch.
'B' |   YES+  |   Biiiiiiiildd...[CR]  | Transmit a FD extended data frame with bit rate switch.
'P' |    -    |   P[CR]                | Poll incoming FIFO for CAN frames (single poll).
'A' |    -    |   A[CR]                | Poll incoming FIFO for CAN frames (all pending frames).
'F' |   YES   |   F[CR]                | Read status flags.
'f' |   YES+  |   f[CR]                | Read detailed status.
'X' |    -    |   Xn[CR]               | Sets Auto Poll/Send ON/OFF for received frames.
'W' |   YES   |   Wn[CR]               | Filter mode setting.
    |         |                        | W0 Dual filter mode (N/A)
    |         |                        | W1 Single filter mode (N/A)
    |    +    |                        | W2 Simple filter mode
'M' |   YES   |   Mxxxxxxxx[CR]        | Set Acceptance Code Register (ACn Register).
'm' |   YES   |   mxxxxxxxx[CR]        | Set Acceptance Mask Register (AMn Register).
'U' |    -    |   Un[CR]               | Setup UART with a new baud rate where n is 0-6.
'V' |   YES   |   V[CR]                | Get software and hardware version number.
'v' |   YES+  |   v[CR]                | Get detailed version information.
'I' |   YES+  |   I[CR]                | Get CANFD controller information.
'i' |   YES+  |   i[CR]                | Get detailed CANFD controller information.
'N' |   YES   |   N[CR]                | Get serial number of the hardware.
    |    +    |   Nxxxx[CR]            | Set serial number of the hardware to xxxx,
    |         |                        | where the new serial number xxxx is a hex value.
'Z' |   YES   |   Zn[CR]               | Set time stamp ON/OFF for received frames only.
    |         |                        | Z0 No timestamp
    |         |                        | Z1 Millisecond timestamp
    |    +    |                        | Z2 Microsecond timestamp
'z' |   YES+  |   znxyy[CR]            | Set the reporting mechanism.
    |         |                        | where x and yy are hex values.
'Q' |   YES   |   Qn[CR]               | Set auto startup feature ON/OFF (from power on). 
    |         |                        | Q0 Auto startup off
    |         |                        | Q1 Auto startup in normal mode
    |         |                        | Q2 Auto startup in listen only mode
----------------------------------------------------------------------------------------------------
```
Where `ii...`, `l` and `dd...` stands for (expressed in hexadecimal):
- `ii...`: CAN ID
- `l`: DLC
- `dd...`: Data byte(s)

DLC (Data length code):
- `0-8`: Same as data length
- `9`: Length = 12
- `A`: Length = 16
- `B`: Length = 20
- `C`: Length = 24
- `D`: Length = 32
- `E`: Length = 48
- `F`: Length = 64



# General rules

All commands to the device must be terminated with CR (Ascii 13) and they are CASE sensitive.

All response from the device is terminated with CR (Ascii 13) except BELL (Ascii 7) for ERROR.
The hex (hexadecimal) values are expressed with capital letters.



# Available ascii commands


## Sn[CR]

Same as CAN232 and CANUSB.

Note:
- Though bit rate can be set with this command, it is recommended to use `s` and `y` commands for a proper bit timing.


## sddxxyyzz[CR]

Setup CANFD nominal bit-rates and bit-timing, where `dd`, `xx`, `yy` and `zz` are hex values.
This command is only active if the CANFD channel is closed.

- `dd`    Prescaler value in hex (01 - FF)
- `xx`    Time seg1 value in hex (01 - FF)
- `yy`    Time seg2 value in hex (01 - 80)
- `zz`    Sync jump width value in hex (01 - 80)

Example:
- `s10460908[CR]`

Setup CANFD nominal bit rate to 125kbps and sampling point to 88.75%.
This is the default setting when the device is powered on.

See bit timing calculator in the link page for the relationship between these parameters and bit rate and bit timing.

Returns:
- CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## Yn[CR]

Setup CANFD data bit-rates, where `n` is 0-2, 4, 5, 8.
This command is only active if the CANFD channel is closed.

Note:
- Though bit rate can be set with this command, it is recommended to use `s` and `y` commands for a proper bit timing.

- `Y0`    500Kbps
- `Y1`    1Mbps
- `Y2`    2Mbps
- `Y4`    4Mbps
- `Y5`    5Mbps
- `Y8`    8Mbps

Example:
- `Y2[CR]`

Setup CANFD data bit rate to 2Mbps.

Return:
- CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## yddxxyyzz[CR]

Setup CANFD data bit rate and bit timing, where `dd`, `xx`, `yy` and `zz` are hex values.
This command is only active if the CANFD channel is closed.

- `dd`    Prescaler value in hex (01 - 20)
- `xx`    Time seg1 value in hex (01 - 20)
- `yy`    Time seg2 value in hex (01 - 10)
- `zz`    Sync jump width value in hex (01 - 10)


Example:
- `y021E0908[CR]`

Setup CANFD data bit rate to 2Mbps and sampling point to 77.50%.
This is the default setting when the device is powered on.

See bit timing calculator in the link page for the relationship between these parameters and bit rate and bit timing.

Returns:
- CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## O[CR]

Same as CAN232 and CANUSB.

Example:
- `O[CR]`

Open the channel, green LED is turned OFF.


## L[CR]

Same as CAN232 and CANUSB.

Example:
- `L[CR]`

Open the channel, green LED is turned OFF.


## C[CR]

Same as CAN232 and CANUSB

Example:
- `C[CR]`

Close the channel, green LED is turned ON.


## riiil[CR]

Transmit a base (11bit) remote frame.
This command is only active if the CANFD channel is open in normal mode and not bus off.

* `iii`   Identifier in hex (000 - 7FF)
* `l`     Data length code in hex (0 - F)

Example: 
- `r100F[CR]`

Sends a CAN remote frame with ID = 0x100 and DLC = F (64bytes).

Returns:
- `z[CR]` or `zr...[CR]` for OK or BELL (Ascii 7) for ERROR.

## Riiiiiiiil[CR]

Transmit a extended (29bit) remote frame.
This command is only active if the CANFD channel is open in normal mode and not bus off.

* `iiiiiiii`   Identifier in hex (00000000 - 1FFFFFFF)
* `l`     Data length code in hex (0 - F)

Example: 
- `R00000100F[CR]`

Sends a CAN remote frame with ID = 0x00000100 and DLC = F (64bytes).

Returns:
- `Z[CR]` or `ZR...[CR]` for OK or BELL (Ascii 7) for ERROR.


## tiiildd...[CR]

Transmit a classical base (11bit) data frame.
This command is only active if the CANFD channel is open in normal mode and not bus off.

* `iii`   Identifier in hex (000 - 7FF)
* `l`     Data length code in hex (0 - 8)
* `dd`    Data byte value in hex (00 - FF)

Example:
- `t10020011[CR]`

Sends a classical CAN data frame with ID = 0x100 and 2 data bytes with the valued 0x00 and 0x11.

Returns:
- `z[CR]` or `zt...[CR]` for OK or BELL (Ascii 7) for ERROR.


## Tiiiiiiiildd...[CR]


Transmit a classical extended (29bit) data frame.
This command is only active if the CANFD channel is open in normal mode and not bus off.

* `iiiiiiii`   Identifier in hex (00000000 - 1FFFFFFF)
* `l`          Data length code in hex (0 - 8)
* `dd`         Data byte value in hex (00 - FF)

Example:
- `T0000010020011[CR]`

Sends a classicle CAN data frame with ID = 0x00000100 and 2 data bytes with the values 0x00 and 0x11.

Returns:
- `Z[CR]` or `ZT...[CR]` for OK or BELL (Ascii 7) for ERROR.


## diiildd...[CR]

Transmit a FD base (11bit) data frame without bit rate switch.
This command is only active if the CANFD channel is open in normal mode and not bus off.

* `iii`   Identifier in hex (000 - 7FF)
* `l`     Data length code in hex (0 - F)
* `dd`    Data byte value in hex (00 - FF)

Example:
- `d200900112233445566778899AABB[CR]`

Sends a CANFD data frame with ID = 0x200 and 12 data bytes.

Returns:
- `z[CR]` or `zd...[CR]` for OK or BELL (Ascii 7) for ERROR.


## Diiiiiiiildd...[CR]

Transmit a FD extended (29bit) data frame without bit rate switch.
This command is only active if the CANFD channel is open in normal mode and not bus off.

* `iiiiiiii`   Identifier in hex (00000000 - 1FFFFFFF)
* `l`          Data length code in hex (0 - F)
* `dd`         Data byte value in hex (00 - FF)

Example:
- `D00000200900112233445566778899AABB[CR]`

Sends a CANFD data frame with ID = 0x00000200 and 12 data bytes.

Returns:
- `Z[CR]` or `ZD...[CR]` for OK or BELL (Ascii 7) for ERROR.


## biiildd...[CR]

Transmit a FD base (11bit) data frame with bit rate switch.
This command is same as `d` except bit rate switch.


## Biiiiiiiildd...[CR]

Transmit a FD extended (29bit) data frame with bit rate switch.
This command is same as `D` except bit rate switch.


## F[CR]

Read status flags.
This command is only active if the CANFD channel is open.

Example:
- `F[CR]`

Read status flags.

Returns:
- `Fxx[CR]` for OK or BELL (Ascii 7) for ERROR,
where `xx` is a hex value with 8 status bits:

0. Sets when CAN Tx buffer overflows.
1. Sets when CAN Rx buffer overflows.
2. Sets when a CAN error counter exceeds warning level (96).
3. Sets when CAN frame is lost in the driver side.
4. Not supported.
5. Sets when a CAN error counter exceeds error passive level (127).
6. Not supported.
7. Sets when a CAN error counter increments.

All flags are cleared after responding to the `F` command.
They are also reset when the channel gets open by `O` command.
Any stored error flag will turn both green and blue LED to constant on.

For example, `F84[CR]` is responded when the device has detected bus error and the error counter is warning level.
Or `F02[CR]` is returned when the device has been receiving too much CAN frames and some of them are lost before processed via USB.


## f[CR]

Read detailed status.
This command is only active if the CANFD channel is open.

Example:
- `f[CR]`

Read detailed status.

Returns:
- `f: <Some thing>=<Some value>[CR]` style information(s) for OK or BELL (Ascii 7) for ERROR.


## Wn[CR]

Set filter mode.
This command is only active if the CANFD channel is closed.

See acceptance filter for details.

- `W0`  Dual filter mode (not supported)
- `W1`  Single filter mode (not supported)
- `W2`  Simple filter mode (default)


## Mxxxxxxxx[CR]

Same as CAN232 and CANUSB.

See acceptance filter for details.


## mxxxxxxxx[CR]

Same as CAN232 and CANUSB.

See acceptance filter for details.


## V[CR]

Same as CAN232 and CANUSB.


## v[CR]

Get detailed version information.
This command is active always.

Example:
- `v[CR]`

Get detailed version information.

Returns:
- `v: <Some thing>=<Some value>[CR]` style information(s) for OK or BELL (Ascii 7) for ERROR.


## I[CR]

Get CAN controller information.
This command is active always.

Example:
- `I[CR]`

Get detailed CAN controller information.

Returns:
- `Ixyzz[CR]` for OK or BELL (Ascii 7) for ERROR,
where `x`, `y` and `zz` are

- `x`   CAN protocol (3 = ISO-CANFD)
- `y`   Reserved
- `zz`  CAN clock in hex (MHz)


## i[CR]

Get detailed CAN controller information.
This command is active always.

Example:
- `i[CR]`

Get detailed CAN controller information.

Returns:
- `i: <Some thing>=<Some value>[CR]` style information(s) for OK or BELL (Ascii 7) for ERROR.


## N[CR]

Get serial number of the device.
This command is active always.

Example:
- `N[CR]`

Get serial number.

Returns:
- `Nxxxx[CR]` for OK (ex. `NA123[CR]`) or BELL (Ascii 7) for ERROR.


## Nxxxx[CR]

Set serial number of the device.

- `xxxx`    The serial number in hex (0000 - FFFF)

Digits 1-9 and letters A-F can be used for serial number.

Example:
- `NA123[CR]`

Set serial number to `A123`.

Returns:
- CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## Zn[CR]

Set timestamp on/off for received frames only.
This command is only active if the CANFD channel is closed.

Unlike CAN232 or CANUSB, this command itself does not write non-volatile memory.
The time stamp mode is stored in non-volatile memory when auto startup feature is enabled by `Q` command.

- `Z0`  Timestamp off
- `Z1`  Milli second timestamp (Reset to 0 at 0xEA60 ms = 60,000 ms)
- `Z2`  Micro second timestamp (Reset to 0 at 0xD693A400 us = 3600,000,000 us)

Example 1:
- `Z0[CR]`

Turn off the time stamp feature (default).

Example 2:
- `Z2[CR]`

Turn on the micro second time stamp feature (default).
Four bytes time stamp is attached behind data bytes of the frame.

Returns:
- CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## znxyy[CR]

Setup the reporting mechanism.
This command is only active if the CANFD channel is closed.

- `n`   Time stamp mode corresponding to `Z` command
- `x`   Reserved
- `yy`  A hex value with 8 bits:

0. Enales (1) or disables (0) Rx frame report.
1. Enales (1) or disables (0) Tx event report.
2. Reserved.
3. Reserved.
4. Enales (1) or disables (0) ESI (Error Status Indicator) in Rx frame and Tx event report.
5. Reserved.
6. Reserved.
7. Reserved.

Example 1:
- `z0001[CR]`

Turn on Rx frame reporting without time stamp or ESI (default).

Example 2:
- `z1012[CR]`

Turn on Tx event with milli second time stamp and ESI.
The ESI bit is placed behind time stamp and `0` is used for error active and `1` for error passive.
No Rx frame is reported in this setting.


Returns:
- CR (Ascii 13) for OK or BELL (Ascii 7) for ERROR.


## Q[CR]

Same as CAN232 and CANUSB

Note:
- Settings for bit-rates (`S`, `s`, `Y` and `y`), filter (`W`, `M` and `m`) and report (`Z` and `z`) is stored in non-volatile memory and automatically applied on every power on.


