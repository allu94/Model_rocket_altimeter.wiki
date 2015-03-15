This project is all about a flight computer for model rockets. The board utilizes an Atmel XMega AVR-microcontroller and an analog pressure sensor. The pressure is read hundreds of times per second with an 12-bit ADC and oversampled to reduce signal noise. The pressure is then compared to the calibrated air pressure on the ground and altitude is calculated. The result is fairly stable with noise magnitude of about +-1 meters.  

When the rocket takes off, a connection breaks starting the back-up timer. Altitude values are being stored to the internal eeprom of the microcontroller at a rate of 4 Hz. If the rocket has reached apogee and is descending below 60 meters (or if the timer runs out), the parachute will be ejected. A led will blink the highest altitude reached.

There is also a 1kHz square wave output for tracking purposes.


