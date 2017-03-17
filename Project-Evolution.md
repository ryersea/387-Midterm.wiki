## Concept to Demo 
I started this project with just the test code for the sensor and the LED.  I created the basic circuit (shown below) and slowly added concepts starting with the piezo speaker, then the timer, and ending with the shield and the capability of tweeting.  Doing this process ensured that the code did not get corrupted by simple mistakes.  It also allowed me to really focus on each new component I was adding without the fear of messing up the previous code.

![Basic Circuit](https://github.com/ryersea/387-Midterm/blob/master/basic%20circuit%20setup.JPG)

## Problems and Challenges

Like with any project, I encountered a few challenges that I had to work through.  The first was the input.  I was struggling to get the motion sensor to work because it was in Digitalread input.  The digital read mode reads the sensor as a 1 or 0. The value was never going to be a 1 so I changed it to the Analog input mode so it would read the actual value from the PIR sensor.

The second problem I encountered was with the actual PIR sensor.  It is a cheaper sensor so the sensitivity of it is low. It was very broad and detecting things that were not heat sources moving.  This was not helping with the accuracy of detecting motion, so I adjusted it so it was more sensitive to get a better reading.  Additionally, the sensor has about an 8-10 second time delay, which affects the motiontime values.  To account for this, I subtracted 8 from the counter value to determine the amount of time motion was detected.

Finally, the last problem I had was with the twitter aspect of the project.  I could not incorporate the counter value with the message that was being tweeted.  It did not like the integer value of motiontime.  I realized that this was because one was a string and one was an int.  To account for this I split the message into two parts as shown below.  Then I concatneated the first string message with the integer and formed a new message.  I then concatenated that message with the lastpart and formed the final message to be tweeted. I did this using the sprintf function which allows a value to be turned into/combined with a string.

`char msg[50];`
`char firstpart[] = "Motion was detected for";`
`char lastpart[] = "seconds.";`

`sprintf(msg, "%s %i", firstpart, motiontime); //concatenates the first string message with the integer and forms a new message`
`sprintf(msg, "%s %s", msg, lastpart); //concatenates the new messge with the last string to form the final message`