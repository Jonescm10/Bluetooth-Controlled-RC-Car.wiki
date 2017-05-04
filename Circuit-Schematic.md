**Objective 1**

Below is a replica of the circuit I have implemented. The motor shield is positioned on the left side of the Arduino and aligned with the pins starting from the left side. Like in my project, the motors are connected to ports M2 and M3. The bluetooth module is shown in red here, the ports for this module is slightly different than the one I am using. On the parts page there is a better diagram of how to connect the bluetooth module. Finally the power is coming from the batter pack on the left, but the positive terminal in red, goes through the switch first before continuing on to the motor shield. 

![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/ECE387_Schematic.png?raw=true)
(These diagrams were produced on Fritzing)

**Objective 2**

Our next diagram shows the circuit containing the Ultrasonic Sensor and its proper connections. It only has four pins two of which are ground and Vcc that are shown here connecting to the same place as the bluetooth module. I just did that as an example, but if you look at the pictures on the home page it shows that I had to solder multiple pins onto the motor driver like the second 5 volt and Vcc needed. Then all you need to do is make sure the other two Echo and Trig pins are connected to two of the digital pulse width modulation ports. 

![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/ECE387_FInalPictures/Screen%20Shot%202017-05-03%20at%2012.45.45%20PM.png?raw=true);