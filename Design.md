For the design of my project, I decided to incorporate an ultrasonic sensor to detect an object, which would then give off an LED if the object gets detected and different piezo tones when the object is detected between two different distance ranges.  

In order to get the ultrasonic sensor to detect an object, I needed to connect the VCC pin to 5V on the Arduino and the ground pin to the ground on the Arduino.  I then attached the echo pin and trigger pin to digital pins, which were then set as an input to echo and an output to trigger. 
```
pinMode(trgPin, OUTPUT); 
pinMode(echPin, INPUT); 
pinMode(green, OUTPUT); 
pinMode(piezo, OUTPUT);
Serial.beg 
```

(ATTACH CODE)

I then used digitalWrite() to set the trigger pin to high then low, which enables there to be a 