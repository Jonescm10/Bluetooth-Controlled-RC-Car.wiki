**Objective 1**

The code for this project is relatively simple. The first thing you need to do is make sure that you include the Adafruit Motor shield library (I have uploaded the library). This allows you to call and control what motor ports need to be powered. Below is the beginning of my code to show the syntax to "include" the library. I then declare the two motors and which ports they are connected to. One aspect specific to my use of an Arduino Mega 2560 instead of an UNO is in my Serial coding. The Mega has multiple TX and RX ports so I used pins 14 and 15 which are RX3 and TX3, that is why my line of coding says "Serial3.begin." I mostly used the Arduino API to help me come up with the code. Understanding how all of the Serial functions and ports work along with setting up the switch statements were the main difficulties and I was able to learn all of this from the API. 

    #include <AFMotor.h>

    // Declaring which motors to power on the motor shield
    AF_DCMotor motor2(2);
    AF_DCMotor motor3(3);

    void setup() {
      // Declaring which RX and TX ports to use and sets 
      // the rate of data transfer from Bluetooth 
      Serial3.begin(9600);



The next example of coding shows the start of the loop. I have created a switch statement to evaluate the byte input from my phone. Each case has a separate character to represent a different direction of movement. 
 
    if(Serial3.available()>0) {

        int inByte = Serial3.read();
        motor2.run(RELEASE);

         // Command from phone to Arduino
        switch (inByte) {  

          // Forward
          case 'f':   
            motor2.run(FORWARD);
            break;
        
          // Backward
          case 'b':
            motor2.run(BACKWARD);
            break;

**Objective 2**

First of all I have uploaded my full code and also just the code to make the car autonomous. As for the implementation of the second objective it did not require too much more code to add. You do need to make sure to "#include" the ultrasonic library for the code to function properly and I have uploaded for convenience. I simply placed a while loop inside of a separate case for the command "a" that will run until it sees the command "s". After which the car will be back in the Bluetooth's control. Below is the added case to allow the autonomous mode. The reason for the middle "else if" statement is because whenever I first turned on my car the ultrasonic sensor would read zero. This caused the car to begin reversing as if something was in front of it. So that fixed the code to allow it to run as desired. The final else statement is for when an object is sensed a foot away. It causes the car to cut power to the rear axel slowing down slightly, reverse back and to the left and then move forward and to the right a little to dodge the object that may be in its way. 

    case 'a':

             while (Serial3.read() != 's') {
              int i = ultrasonic.Ranging(INC);
              motor2.run(RELEASE);

              if ( i > 12 ) {
                motor2.run(FORWARD);
              }
              else if (i == 0) {
                motor2.run(FORWARD);
              }
              else {
                motor2.run(RELEASE);

                motor2.run(BACKWARD);
                delay(1500);

                motor3.run(BACKWARD);
                delay(1000);

            motor2.run(FORWARD);
            motor3.run(FORWARD);
            delay(1000);

            motor3.run(RELEASE);
            Serial.print(ultrasonic.Ranging(INC));
          }
        }
        motor2.run(RELEASE);
        break;
 