**Parts List:**

- Arduno Mega 2560 (can use Ardunio UNO as well just requires more soldering)
- L293D Driver 
- HM-10 Bluetooth 4.0 Module
- HC-SR04 Ultrasonic Sensor
- popsicle sticks
- glue and/or tape
- Basic RC car from any common store(Amazon, Walmart, etc). The average car should come with two DC motors, one to power the rear axel and one to power the front steering column
- iPHone(I will be using an iPhone 6) with the application "LightBlue Explorer" 

The L293D Driver allows for up to 4 DC motors, 2 servo motors or 2 stepper motors to be powered. It can be powered externally or from the Arduino, but for this operation it will be powered from the 4 AA batteries that fit into the power supply compartment in the bottom of the car's frame. I am going to use motor ports 2 and 3 because these line up the best with the lay out of my RC car's DC motors. The external power is then attached at the bottom power supply ports(in this image) to supply power to the Arduino and the Motor driver. If you look to the right of the external power supply ports, you see 2 contacts labeled "pwr jmp." If you plan to power the driver and arduino separately you want to make sure these 2 contacts are not connected, otherwise, I have them connected as shown so that the two share the power supply. ![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/L293D%20Driver.jpg?raw=true)

The HM-10 Bluetooth Module is made by multiple companies but there are also fake or not fully functional models you can receive so be careful when purchasing this item. The connection for this module to the Arduino is fairly simple, just make sure to switch the RX with TX pins from the module to the Arduino. The diagram below shows this better.
 ![](https://github.com/Jonescm10/Bluetooth-Controlled-RC-Car/blob/master/Sunfounder_HM-10.png?raw=true)

The HC-SR04 Ultrasonic sensor I used was made by Sunfounder. It can provide a stable signal for an accurate reading up to 5m and then still have some reading up to 7m. Operating at 5 volts it uses the "MCU STC15W104" which has a built in clock. The wiring of this sensor can be viewed under "Objective 2" on the Circuit Schematic page, but it is quite simple. The VCC and Ground are soldered on to the motor driver at the 5 volt and common ground ports respectively. While the Trig and Echo pins are soldered to the pins 12 and 10. You can use several different ports, just make sure it is one of the pulse width modulation pins. ![](https://www.sunfounder.com/media/catalog/product/cache/1/image/1800x/040ec09b1e35df139433887a97daa66f/6/_/6_5_9.jpg) 


