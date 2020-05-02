## Link Port

The link port on the Virtual Boy is used for communications between two systems. No link cable was ever manufactured for Virtual Boy, and no commercial games are known to support communications.

The link port contains 8 pins and is keyed. The following diagram depicts the link port, looking into the socket from the bottom of the Virtual Boy unit:
```
  ____________
 /            \
|  1  2  3  4  |
| ============ |
|  5  6  7  8  |
'--------------'
```

_Editor's Note: The following description of pin connections may not be 100% accurate._

When linking pins with a link cable, the following connections need to be made:

```
Pin 1 -> Pin 1
Pin 2 -- Not connected
Pin 3 -> Pin 3
Pin 4 -> Pin 8
Pin 5 -- Not connected
Pin 6 -> Pin 6
Pin 7 -> Pin 7
Pin 8 -> Pin 4
```

### 0x02000000 - Link Control Register (R/W, with exceptions)
```
Bit  7     R/W   Disable Link Interrupt
Bits 6-5   ---   Not used
Bit  4     R/W   Clock Select
Bit  3     ---   Not used
Bit  2      W    Transmit/Receive
Bit  1      R    Communication Status
Bit  0     ---   Not used
```
Setting Disable Link interrupt to 1 will prevent Link interrupt from being raised. When enabled, Link interrupts occur after a communication completes. Link interrupts have an exception code of `0xFE30` and branch CPU execution to address `0xFFFFFE30`.

Clock Select is used to determine the clock source for communications. One Virtual Boy system must be configured as a master, and the other as slave. The master will transmit the clock signal, and the slave will listen for it.

```
• 0 - Internal clock (master)
• 1 - External clock (slave)
```
Setting Transmit/Receive to 1 will initiate a communication between Virtual Boy systems. Both systems must set this bit in order for communication to occur. Additionally, both systems will transmit and receive data simultaneously. Setting this bit to 0 has no effect; it is only used to perform the communication operation.

Communication Status will be set to 1 during communication, and 0 when the link is idle.

### 0x02000008 - Link Transmit Data (W/R)
### 0x0200000C - Link Receive Data (R)
```
Bits 7-0   Data
```
These 8-bit registers are used to store and retrieve data to be sent and received during a link communication, respectively. Link Transmit Data must be set prior to transmission, and Link Receive Data should not be read before communication completes. Communication status can be determined with the Link Control Register.

### 0x02000004 - Auxiliary Link Register (R/W, with exceptions)
```
Bit  7     R/W   Disable Link Interrupt
Bits 6-5   ---   Not used
Bit  4     R/W   Interrupt Compare
Bit  3     R/W   Aux Transmit Data
Bit  2      R    Aux Receive Data
Bit  1     R/W   Enable Aux Link
Bit  0      R    Aux Link Status
```
_Editor's Note: This register is not well understood. Information in this section may not be 100% accurate._

The Auxiliary Link optionally sends 1 bit of information between Virtual Boy systems upon completion of a data communication as performed with the Link Control Register. The value of the Aux bit can be automatically checked against the configuration of this register to raise a Link interrupt. As with the Link Control Register, Link intererupts raised by the Auxiliary Link Register also have an exception code of `0xFE30` and branch CPU execution to address `0xFFFFFE30`.

Setting Disable Link Interrupt to 1 will prevent Link interrupts from being raised by the Auxiliary Link.

Interrupt Compare stores the value to check received Aux data against to determine whether to raise a Link interrupt. If Aux Receive Data matches Interrupt Compare, and Aux Link interrupts are enabled, a Link interrupt will be raised.

Aux Transmit Data contains the value to send on the Aux Link when a normal Link communication completes.

Aux Receive Data contains the value received on the Aux Link when a normal Link communication comletes.

_Editor's Note: The function and significance of Aux Link Status is not apparent at this time. Perhaps it's set when the 1 Aux bit is being transmitted?_