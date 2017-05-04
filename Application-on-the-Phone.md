The application that I am using to control the car is called "LightBlue Explorer." It is a very functional app that allows you to connect very easily to the HM-10 Bluetooth module. The module should show up right away as you enter the app and when properly connected your screen should look like this. 

![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/Connect%20screen.jpg?raw=true)

Then by clicking on the bar in the middle of the previous screen, you can make sure to change the output in the top corner of the screen from "Hex" to "UTF-8 String." Then on the command screen, you can write the character that you would like to send. So I made a separate command for each direction the car can move. The autonomous command will run until the Arduino receives the "s" command. 
s = stop,
f = Forward,
b = Backward,
l = Forward and Left,
r = Forward and Right
a = Autonomously Run

![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/Command%20Screen.jpg?raw=true)