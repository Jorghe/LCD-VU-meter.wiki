An audio signal is delivered to a LiquidCrystal Display and plots over time with Arduino.

The method implemented is to get a signal from an audio Jack and run it through an Amplifier LM324 and then the same signal is mapped directly in the arduino program and then delivered as arrays to a Liquid Crystal Display (LCD) with HD44780 interface. The following diagram describes the process.

![Diagram](https://github.com/Jorghe/LCD-VU-meter/blob/master/Diagrama.png)

This four step process is described in the following pages:

* The analog audio signal
* The LM324 Amplifier
* The construction of the Arduino program
* The LCD output signal

Every stage is studied carefully to enhace different methodologies, from analog input signals and the amplifier, to the Arduino functions to deliver the output to the LCD.