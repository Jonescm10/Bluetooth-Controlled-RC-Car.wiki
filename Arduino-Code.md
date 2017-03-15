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