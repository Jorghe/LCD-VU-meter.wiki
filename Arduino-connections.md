First of all, the LCD is connected to the Arduino as the [Hello World](https://www.arduino.cc/en/Tutorial/HelloWorld) program of Arduino suggests: 

![LCD Diagram](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)

Also, as I mentioned in the previous [LM324 section](https://github.com/Jorghe/LCD-VU-meter/wiki/Amplifier-LM324), the Analog input A0 is connected to the **PIN 1** of the IC, the amplifier output.

With that said, the program is just divided in 2 main sections, **a function** I called, and the **loop** cycle.

The loop section is 

``` arduino
  // Map every analog sound input and scale it to 16 segments, from 0 to 15
  salida=map(analogRead(sonido),0,700,0,15);

  // Call function from the previous mapped value 
  vumetro(salida);

  // Repeat this function every 500 miliseconds
  delay(500);
```

Which gets the analog value of A0 that comes from the LM325 and then map it to segment the value into 16 pieces, then each value is stored in ```salida```. The function ```vumetro()``` is described at the end and is called with the previous mapped value of ```salida``` and then the delay.

An array is created in order to store the values of every possible value, since the binary number is easy to read as a programmer, I kept the ```0b00000``` and ```0b11111``` values, meaning that a row is empty or a row is filled respectively. So if the mapped value of 0 is in the A0 input, it'll evaluate salida as 0 and will enter into the first condition of ```salida == 0``` so it'll write the corresponding array into the LCD.

``` arduino
void vumetro(int salida)
{
  // Creating every character according to the corresponding byte
byte clearChar[8]= {0b00000,0b00000,0b00000,0b00000,0b00000,0b00000,0b00000,0b00000};
byte  Char0[8]   = {0b00000,0b00000,0b00000,0b00000,0b00000,0b00000,0b00000,0b11111};
.
.
.

  // Load character to the LCD
 lcd.createChar(0, Char0);
 lcd.createChar(1, Char1);
.
.
.
  
  // This tests the mapped value of salida and according to that value, the output will be 
if(salida==0)
  {
     lcd.setCursor(4,0);
     lcd.write(8);
     lcd.setCursor(4,1);
     lcd.write((byte)0);
  }
else if(salida==1)
   {
     . . .
   }
.
.
.
```

> There is a large explanation in the ```(byte)0``` thing, and why you cannot just put the 0 value there that is explained in [this thread](http://forum.arduino.cc/index.php?topic=74666.0).
