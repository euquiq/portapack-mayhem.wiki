# MAX2837 Transceiver
Its **VCO** (Voltage Controlled Oscillator) will maintain lock while inside +/- 40ºC variation from ambient temperature.

It turns out that our Portapack keeps a history track of this temperature, by means of an On-Chip Digital Temperature Sensor Read-Out inside the MAX2837.

## Temperature digital output

The **temp_sense** register is located at address 7 (00111)

It's digital output can be read at DOUT pin through SPI A4:A0 = 00111, D4:D0

TA = +25ºC  -> 01111
TA = +85ºC  -> 11101
TA = -40ºC  -> 00001


Apparently there is some work done inside portapack for measuring MAX 2837 radio transceiver temperature.

This should be viewed inside DEBUG -> TEMPERATURE

AT this time in current portapack - mayhem it appears not to be working.
