This project is all about a flight computer for model rockets. The board utilizes an Atmel XMega AVR-microcontroller and an analog pressure sensor. The pressure is read hundreds of times per second with an 12-bit ADC and oversampled to reduce signal noise. The pressure is then compared to the calibrated air pressure on the ground and altitude is calculated. The result is fairly stable with noise magnitude of about +-1 meters.  


