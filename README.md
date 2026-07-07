//An Arduino project simulated on Tinkercad to control 4 servo motors simultaneously. The code triggers a "Sweep" motion across all motors for exactly 2 seconds using millis(). Once the time is up, all motors automatically move and hold their position at 90 degrees.

#include <Servo.h>

Servo servo1;  
Servo servo2;  
Servo servo3;
Servo servo4;

int pos = 0; 

void setup() {
  
  servo1.attach(9);
  servo2.attach(10);
  servo3.attach(11);
  servo4.attach(6);
}

void loop() {
  
  if (millis() < 2000) {
    
   
    for (pos = 0; pos <= 180; pos += 1) {
      if (millis() >= 2000) break; 
      servo1.write(pos);
      servo2.write(pos);
      servo3.write(pos);
      servo4.write(pos);
      delay(10); 
    }
    
   
    for (pos = 180; pos >= 0; pos -= 1) {
      if (millis() >= 2000) break; 
      servo1.write(pos);
      servo2.write(pos);
      servo3.write(pos);
      servo4.write(pos);
      delay(10);
    }
    
  } else {
    
    servo1.write(90);
    servo2.write(90);
    servo3.write(90);
    servo4.write(90);
  }
}
