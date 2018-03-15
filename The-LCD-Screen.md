![](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)
The Circuit was built using the tutorial from the Arduino website. Although the potentiometer was removed because it seemed to not be important to the overall function of the Screen. 
# The Pins
Pins 15 and 16 are provided voltage and grounded respectively because they independently power the backlight of the LCD screen. Other pins of note are Pin 3 which is the r/w pin and is set to ground. Pin 2 is the RS pin which is connected to pin 2 on the Arduino and Pin 4 on the screen is the enable Pin which is connected to Pin 3 on the Arduino. 
# The Code
The code specifically for the LCD can be found from the LCD library on the Arduino website. The home page can be found [here](https://www.arduino.cc/en/Reference/LiquidCrystal). The LCD print sample code which is used to display the code can be found [here.](https://www.arduino.cc/en/Reference/LiquidCrystalPrint)
Finally, the code for accepting serial input and adjusting the output in real time can be found from user Robin2 on Arduino website. Post found [here](https://forum.arduino.cc/index.php?topic=288234.0) and repurposed to work for the LCD screen by me. 