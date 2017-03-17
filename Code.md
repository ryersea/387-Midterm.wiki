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


## My modifications

## Code Explanation
walk through each part of code