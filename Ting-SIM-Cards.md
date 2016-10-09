# All About Ting SIM Cards #

Two cellular standards exist in the United States: GSM (T-Mobile and AT&T) and CDMA (Verizon and Sprint).  This project uses a GSM (Global System for Mobile Communications or Groupe Special Mobile) modem.

[Ting.com](https://ting.com/) provides SIM cards that will be used in the project's [SIM900 module.](http://www.sainsmart.com/sim900-gprs-gsm-board-quad-band-module-kit-for-arduino-high-quality-new.html)  Ting SIM cards currently [cost $9](https://ting.com/shop/gsmSIM), and service plus text messaging [generally costs about $10 a month.](https://ting.com/rates)  Ting utilizes the T-mobile network, so coverage is generally [limited to areas of dense population and highways.](https://ting.com/coverage#undefined)

Ting SIM card activation requires the [IMEI](https://en.wikipedia.org/wiki/International_Mobile_Station_Equipment_Identity) number printed on the modem, as well as the number found printed on the SIM card.  (Both numbers can also be read electronically by interfacing with the SIM900 through a UART connection and issuing "AT" commands).  SIM card activation can only occur during Ting business hours, 8AM - 1AM EST on weekdays, and 8AM - 11PM EST on weekends.

The Ting website allows the SIM card user to set limits and warnings on voice, SMS, and data usage.  This feature is useful to block the SIM card from receiving data or voice communication and needlessly increasing the monthly bill.