# Home Appliances Control

Bluetooth-controlled lamp and plug with door status and a temperature alarm, for the TM4C123GH6PM (CSE322, Fall 2026).

## Wiring

| Pin | Connection |
|-----|------------|
| PA2 / PA3 | Lamp / plug relay |
| PA4 | Door reed switch (to GND) |
| PE3 | LM35 output |
| PB0 / PB1 | HC-05 TXD / RXD |

## Protocol

Text lines ending in `\n`, 9600 baud.

- **App to board:** `LAMP:1/0`, `PLUG:1/0`, `LIMIT:n`, `STATUS?`
- **Board to app:** `TEMP:27.5`, `DOOR:OPEN/CLOSED`, `ALARM:1/0`, `ACK:<command>`, `ERR:<line>`

## Build

Add the `.c` files to an IAR Embedded Workbench for Arm project targeting the TM4C123GH6PM. TI's `tm4c123gh6pm.h` must be on the include path.


