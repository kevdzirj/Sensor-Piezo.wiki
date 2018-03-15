For the design of my project, I decided to incorporate an ultrasonic sensor to detect an object, which would then give off an LED if the object gets detected and different piezo tones when the object is detected between two different distance ranges.  

In order to get the ultrasonic sensor to detect an object, I needed to connect the VCC pin to 5V on the Arduino and the ground pin to the ground on the Arduino.  I then attached the echo pin and trigger pin to digital pins, which were then set as an input to echo and an output to trigger. 

```
pinMode(trgPin, OUTPUT); 
pinMode(echPin, INPUT); 
pinMode(green, OUTPUT); 
pinMode(piezo, OUTPUT);
Serial.beg 
```

I then used digitalWrite() to set the trigger pin to high then low, which enables there to be a pulse transmitted.  I then set the echo pin to high to and used the pulseIn() function to get the amount of time in microseconds of the time the wave took to leave the sensor and hit the object and go back to the sensor.  I then divided this time by 2 and converted it to centimeters by using the speed of sound constant to get the distance from the sensor to the object being detected.

```
digitalWrite(trgPin, HIGH); 
delayMicroseconds(10);
digitalWrite(trgPin, LOW); //starts the internal clock by sending out a "ping"
microsecond = pulseIn(echPin, HIGH); 
centimeter= ((microsecond/2)*.03436); 
```

Next, I use different if statements to give different ranges for the object to be detected in.  Different tones of the piezo are then put in different if statements with different delays.  Different tones are given off at different if statements.

```
if (centimeter < 25 && centimeter > 0) { 
  digitalWrite(green,HIGH); 
  tone(piezo, 1000);
  delay(500);
  noTone(piezo);
  delay(5);
} 

 if (centimeter >=25 && centimeter <=75){
  digitalWrite(green,HIGH); 
  tone(piezo, 200);
  delay(50);
  tone(piezo, 400);
  delay(50);
  tone(piezo, 600);
  delay(50);
  tone(piezo, 800);
  delay(50);
  noTone(piezo);
}
```
A light is also kept on when distance between 0 and 75cm is detected, and it is turned off when an object is not detected as shown in the else statement.
```
else { 
digitalWrite(green,LOW); 
} 
```

