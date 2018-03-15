Welcome to the Midterm387 wiki!
My midterm project involves taking keyboard input from the Serial.read() function from the Arduino and converting the character, whether it is a number, capital or lowercase letter, into hexadecimal and displaying that converted value on the LCD screen. 
# What is it?
My project is essentially a calculator but for characters into hexadecimal and not for numbers. So it's cooler and edgy. Unlike you nerds. 
# What Problem Does It Solve?
It doesn't solve a problem an ascii table does not. However, it is a step or two easier than googling it. And Googling things is so much work. 
# How Does it work?
Using the Serial.begin() function, the serial monitor in the Arduino will take keyboard input from the computer and convert that into hexadecimal just by setting an output variable equal to the equivalent value from an ascii table and then the lcd.print() will print that output variable to the screen using the LCD library in arduino
 