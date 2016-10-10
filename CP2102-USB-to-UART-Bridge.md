This part still under construction...

## Overview ##

The [Kedsum CP2102 cable](https://www.amazon.com/gp/product/B009T2ZR6W/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1) converts USB to UART, allowing the user to interact with SIM900 module directly from a terminal program.  The Kedsum cable is used to develop and debug the hardware device, but is not a component in the final hardware product.

First, this section will go over the physical set-up, then the Software interface.

## Phsyical Set-Up ##

The physical set-up is shown in the image below.  Note that an addition male-to-female USB cable is needed to use the Kedsum cable more than a few inches away from the computer's USB port.



## Software Interface ##

The "Serial Monitor" in found in the Arduino IDE is sufficient to begin learning, but not sufficient to send SMS messages due to one flaw.  After Sending an "AT" command to the SIM900 unit over the UART connection, a carriage return character, as well as a linefeed/new line character are issued to let the the SIM900 know that the command or line is complete.  These ASCII characters (0x0D and 0x0A, respectively) can be sent through the Arduino IDE Serial monitor.  A third necessary character, 0x1A on the ASCII table cannot be sent through the Arduino IDE Serial monitor.  This character, 0x1A, is necessary to finalize the sending of an SMS message.

IMPORTANT:  This **does not** mean that the Atmel chip with Arduino code cannot send a text message.  A microcontroller with Arduino code is fully capable of sending an SMS message when connected to a SIM900 module through a serial UART connection.  The Arduino uses C escape characters to accomplish this. Carriage return is "\r", Line Feed is "\n", and 0x1A on the ASCII table is sent using "\x1A".

