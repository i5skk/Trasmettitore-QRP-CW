# Trasmettitore-QRP-CW con potenza di circa 5-7 W a seconda della banda.
The TX VFO is a modified PU2CLR SI5351 VFO. 
The Brazilian OM VFO was the origin and the link is here.

https://projecthub.arduino.cc/CesarSound/10khz-to-225mhz-vforf-generator-with-si5351-version-2-acdc25

I modified it in ordeer to obtain what I needed. I have a shift for using the VFO/TX aside a separate iso-frequency Receiver, and modified the tuning steps values.
The bands are 13 up to 4 MHz, but not used at present.
Following the VFO there is a simple driver amplifier and the PA using a simple and famous RD16HHF FET from Mitsubishi. After the PA simple low pass filter for bands as you like.
