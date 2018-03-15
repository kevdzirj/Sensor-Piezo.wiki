This will describe what I clearly have done.

For this project, I created all of the variables and set each pinMode() to the correct input and output.  

In the void loop, I was not fully sure how to start, but after meeting about how to start the sensor I learned that I needed to set the trip pins to high then to low.  I also read about a way to measure the wave time, which gave me the pulseIn() function.  

I realized that in order to get different tones into different distance ranges, I would need to add different if statements, which would need the green pin to be turned on (to light up the light) and the tone, which incorporated different frequencies and delays to give different sounds from the piezo.  I then used an else statement to turn off the led.  