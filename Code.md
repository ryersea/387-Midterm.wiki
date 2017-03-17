## Reference Code and Libraries
I used the libraries available with the Arduino Uno.  I also used the twitter and Ethernet libraries.  Additionally, to start my project I used the code shown below that came from the Arduino website for testing a PIR sensor.  I also used the basic twitter code.  

Basic Code for Testing a PIR Sensor:

`/*`
 `* PIR sensor tester`
 `*/`
 
`int ledPin = 13;                // choose the pin for the LED`
`int inputPin = 2;               // choose the input pin (for PIR sensor)`
`int pirState = LOW;             // we start, assuming no motion detected`
`int val = 0;                    // variable for reading the pin status`
 
`void setup() {`
  `pinMode(ledPin, OUTPUT);      // declare LED as output`
  `pinMode(inputPin, INPUT);     // declare sensor as input`
 
  `Serial.begin(9600);`
`}`
 
`void loop(){`
  `val = digitalRead(inputPin);  // read input value`
  `if (val == HIGH) {            // check if the input is HIGH`
    `digitalWrite(ledPin, HIGH);  // turn LED ON`
    `if (pirState == LOW) {`
      `// we have just turned on`
      `Serial.println("Motion detected!");`
      `// We only want to print on the output change, not state`
      `pirState = HIGH;`
    `}`
  `} else {`
    `digitalWrite(ledPin, LOW); // turn LED OFF`
    `if (pirState == HIGH){`
      `// we have just turned of`
      `Serial.println("Motion ended!");`
      `// We only want to print on the output change, not state`
      `pirState = LOW;`
    `}`
  `}`
`}`

Basic Twitter Code:

`#include <SPI.h> // needed in Arduino 0019 or later`
`#include <Ethernet.h>`
`#include <Twitter.h>`

`// The includion of EthernetDNS is not needed in Arduino IDE 1.0 or later.`
`// Please uncomment below in Arduino IDE 0022 or earlier.`
`//#include <EthernetDNS.h>`


`// Ethernet Shield Settings`
`byte mac[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };`
`int counter = 10;`

`// If you don't specify the IP address, DHCP is used(only in Arduino 1.0 or later).`
`//byte ip[] = { 192, 168, 2, 250 };`

`// Your Token to Tweet (get it from http://arduino-tweet.appspot.com/)`
`Twitter twitter("3494178987-W3isStL6pSv8RxNmWRGAaFhUyz0rLOsQlhGbsSw");`

`// Message to post`
`//char msg[] = "Motion was detected for " + counter + " seconds";`
`char msg[50];`
`char firstpart[] = "Motion was detected for";`
`char lastpart[] = "seconds.";`

`void setup()`
`{`
  `delay(1000);`
  `sprintf(msg, "%s %i", firstpart, counter);`
  `sprintf(msg, "%s %s", msg, lastpart);`

  `//Ethernet.begin(mac, ip);`
  `// or you can use DHCP for autoomatic IP address configuration.`
  `Ethernet.begin(mac);`
  `Serial.begin(9600);`
  
  `Serial.println("connecting ...");`
  `if (twitter.post(msg)) {`
    `// Specify &Serial to output received response to Serial.`
    `// If no output is required, you can just omit the argument, e.g.`
    `// int status = twitter.wait();`
    `int status = twitter.wait(&Serial);`
    `if (status == 200) {`
      `Serial.println("OK.");`
    `} else {`
      `Serial.print("failed : code ");`
      `Serial.println(status);`
    `}`
  `} else {`
    `Serial.println("connection failed.");`
  `}`
`}`

`void loop()`
`{`
`}`

## My modifications

I changed many things in the above reference codes.  In the testing code for the PIR sensor, I changed the digitalread to an analog read for better results.  I also added a counter, code for an alarm through a piezo speaker, as well as incorporated a code for tweeting in the loop. I used the twitter code as a test to ensure that I could send a message through the arduino.  However, in my final code, I changed how the message was sent through twitter because I needed to concatenate the string with the integer value from the counter subtracting the buffer time of about 8 seconds.

## Code Explanation
The first part of the code includes the libraries needed for my project.  These include the timer library, the Ethernet library, and the twitter library.  The next step is to set up the shield so it can access the internet.  This is done using a MAC (Media Access Control) address.  It is a globally unique identifier for a particular device.  The one in the code is the basic MAC address.  Additionally the shield needs to be assigned an IP address.  In my code this is done with DHCP.  The Ethernet is assigned all of these with the ethernet.begin function.
The next step is to define the token to tweet using OAuth which allows easier access for the arduino with the login process on twitter.  After that I define and initialize my variables, as well as create the message that the arduino will be tweeting.  I broke it into two separate messages so I could incorporate the motiontime value.  The setup is just setting the inputs and outputs.
I then place the twitter code in a function to call it later in the code.  I read the input value from the sensor (It’s usually around 436).  I then state that if the value is greater than 200, then the LED will turn on and it will print on the serial monitor screen, “Motion Detected”.  If the motion is detected for 30 seconds or longer, the alarm will sound.  
If motion is not detected, the LED will remain off (or turn off if it is switching from the motion state to the no motion state)  The serial monitor will print “motion ended” and it will tweet “Motion was detected for motiontime value seconds.”
