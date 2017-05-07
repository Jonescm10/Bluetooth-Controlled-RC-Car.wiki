For this project there are two objectives. Each page goes into details of what you need to do to specifically for both objective 1 and 2. Objective 1 was the midterm and objective 2 is the final.


**Objective 1**

The main objective in this project is to take apart an RC car and transform it into one that can be controlled via Bluetooth. I used an Arduino Mega 2560, HM-10 Bluetooth module, L293D Driver shield, and the two DC motors that came with the RC car to make this happen.This is not an overly complicated project, but there are multiple parts that go in to this transformation that have a very specific placement and role. 

**Overview Introduction**

![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/top_view.jpg?raw=true)

This is the top view of the final product. As you can see the motor driver fits into a certain number of pins sitting directly on top of the Arduino. The 2 DC motors are located at the front and back of the car, front is towards the right. Both motors connect directly into the M2 and M3 ports on the driver shield while the switch for the power supply connects to the external power source. The final 4 wires all connect to the bluetooth module that cannot be seen in this first picture. The wires connect from the appropriate contacts on the module and into the RX3, TX3, 5V and Ground on the Arduino.

![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/sideview.jpg?raw=true)
Side view.
![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/Bluetooth_rearview.jpg?raw=true)
Rear view where Bluetooth module is connected.


**Objective 2**

The secondary objective for this project is to create a second mode that the car can function on. This mode will have slight modifications including a ultrasonic sensor and a few structural changes. These changes will allow the car to run completely on its own. The ultrasonic sensors will be able to detect an object a certain distance away, process that information and respond accordingly to dodge the object. 

**Changes From Objective 1's Car**

From the overview in this first picture you can see that several things have changed on the car. I have soldered on 5 more wires to the motor driver so that the ports it rests in on the Arduino can be used. I also cut off a few parts of the RC car's frame so that the Arduino can rest flatter on the chassis and is no longer suspended as it used to be in the second picture towards the top of this page. Then in the next picture below you can see the front of the car where the ultrasonic sensor has been mounted onto a popsicle stick surface. The third picture shows the new mounting of the bluetooth module that previously was just resting on the back free to bounce around a little. 

![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/ECE387_FInalPictures/topview_final.jpg?raw=true)
Top view
![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/ECE387_FInalPictures/frontview_Final.jpg?raw=true)
Front View
![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/ECE387_FInalPictures/backview_Final.jpg?raw=true)
Rear View