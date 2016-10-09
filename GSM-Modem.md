# GSM Modem Interface and Information #

The sub-sections of this section of the wiki will contain information about interfacing with the SIM900 module.

The [SainSmart SIM900 module](http://www.sainsmart.com/sim900-gprs-gsm-board-quad-band-module-kit-for-arduino-high-quality-new.html) takes care of some of the external circuitry required for the SIMCOM SIM900 modem to run properly, such as:
- Reset Circuitry
- Breakout of power and UART pins
- Breakout of antenna SMA connector
- Connection to SIM card sleeve
- Reduction of 5V input to levels acceptable levels.

(The Sainsmart module uses a diode in series with the 5V input and the SIM900 to drop the input voltage to 4.1V.  This can be confirmed by issuing the AT command "AT+CBC" through the UART connection on the TXD and RXD pins.  The SIM900 specification calls for 3.2V - 4.8V input, with 4.0V nominal.)