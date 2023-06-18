# arduino-arm.ino
## Global variable initialization

``` c
Servo servos[6];
// YELLOW: CLAW
// WHITE: WRIST-ROLL
// ORANGE: WRIST-PITCH
// PINK: ELBOW

const int servos_defaultPos[6] = {90, 120, 180, 0, 0, 170};

int servos_savedPos[6];
int servos_currPos[6];
int servos_wishPos[6];

int pinOffset = 5;
int msdelay = 20;

String dataIn = "";
```

At the top of the file, you can see the initialization of various global variables used throughout the code.
Here, you can see:
- ```Servo servos[6]```, a Servo array that holds all of our servo motors,
- ```const int servos_defaultPos[6]```, an immutable int array that holds the default positions of the motors,
- ```int servos_savedPos[6]```, ```int servos_currPos[6]```, ```int servos_wishPos[6]```, int arrays that contain the previous positions, current positions, and desired positions of our Servo motors,
- ```int pinOffset```, an int containing the offset from 0, of which pin is allocated to the first motor,
- ```int msdelay```, an int containing the delay between each movement of the motor measured in milliseconds,
- and ```String dataIn```, a String containing the data inputted from serial.

## setup()
```c
void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
  pinMode(0, INPUT);
  pinMode(1, OUTPUT);
  Serial.begin(38400);
  Serial.setTimeout(100);
  initServos();
  restorePos(servos_defaultPos);
}
```
In the setup function, we initialize a variety of the variables mentioned above, alongside open up a few crucial pins, and open a serial port for communication between our devices.
- ```pinMode(LED_BUILTIN, OUTPUT)``` initializes our built-in LED on the Arduino Uno R3 so that it can be used,
- ```pinMode(0, INPUT)``` initializes pin 0 to be used as serial input,
- ```pinMode(1, OUTPUT)``` initializes pin 1 to be used as serial output,
- ```Serial.begin(38400)``` opens serial port with baud rate 38400,
- ```Serial.setTimeout(100)``` sets timeout for serial inputs,
- ```initServos()``` executes the initServos function to initialize all Servo motors,
- ```restorePos(servos_defaultPos)``` restores the Servo motors to their default positions as specified within the servos_defaultPos array.

## loop()
```c
void loop()
{
  // put your main code here, to run repeatedly:
  if (Serial.available() > 0)
  {
    dataIn = Serial.readString();
    Serial.println("Received: \"" + dataIn + "\"");
    if (dataIn == "RESET")
    {
      Serial.println("Resetting Servos...");
      restorePos(servos_defaultPos);
      Serial.println("Done.");
    }
    else if (dataIn.substring(0, 5) == "WRITE")
    {
      Serial.println("Writing to Servos...");
      convertDataToWishPos(dataIn.substring(5));
      moveServos();
      Serial.println("Done.");
    }
    else if (dataIn == "BLINK")
    {
      Serial.println("Blinking onboard LED...");
      digitalWrite(LED_BUILTIN, HIGH);
      delay(1000);
      digitalWrite(LED_BUILTIN, LOW);
      delay(1000);
      digitalWrite(LED_BUILTIN, HIGH);
      delay(1000);
      digitalWrite(LED_BUILTIN, LOW);
      Serial.println("Done.");
    }
  }

  delay(100);
}
```
First the code checks if a serial connection is available, and takes input from serial if available.  
Then, it compares the input to determine what operation to perform on the motors and Arduino.  
  
If the input equals "READ", it calls the ```restorePos(servos_defaultPos)``` to reset the Servo into its default positions.
  
If the first five letters of the input spell out "WRITE", then the Arduino will perform a write operation on each motor by converting the positions (or wish positions) given by the input into something the Arduino can use.  
Once this conversion is made, it calls the ```moveServos()``` function to write the Servos into the desired positions.  
  
If the input equals "BLINK", it blinks the built-in LED on the Arduino 2 times.

## convertDataToWishPos(String data)
```c
void convertDataToWishPos(String data)
{
  String tempStr = data;
  int savedIndex = 0;

  for (int i = 0; i < sizeof(servos_wishPos)/sizeof(servos_wishPos[0]); i++)
  {
    String chunk_before = tempStr.substring(savedIndex);
    tempStr = chunk_before;
    savedIndex = chunk_before.indexOf(",")+1;
    String chunk_after = chunk_before.substring(0, chunk_after.length()+2);
    servos_wishPos[i] = chunk_after.toInt();
  }
}
```
This function converts the given String, data, into an int array, which is then fed into the ```servos_wishPos``` array to update the desired positions of the motors.
This is done through a chunking method where it uses substring to chunk and tokenize each given position and writes it into ```servos_wishPos```, for each ```servos_wishPos``` index.
This assumes that String ```data``` is given such that each positional value is delimited by a comma delimiter.  
ex: ```String data = 180,143,123,80,125,69```

## moveServos()
```c
void moveServos()
{
  for (int i = 0; i < sizeof(servos)/sizeof(servos[0]); i++)
  {
    Serial.println("Writing " + String(i) + ": " + String(servos_currPos[i]) + " --> " + String(servos_wishPos[i]));

    int dir = servos_currPos[i] - servos_wishPos[i]> 0 ? -1 : 1;
    while (servos_currPos[i] != servos_wishPos[i])
    {
      servos_currPos[i] += dir;
      servos[i].write(servos_currPos[i]);
      delay(msdelay);
    }
  }
}
```
This function smoothly moves the motors by iterating through each motor, then moving the motor by +1 or -1 degrees and updating the ```servos_currPos``` to fit the new position, relative to the difference between the current position of the motor. Between each write, the Arduino waits ```msdelay``` milliseconds to control the speed of the motor.

## initServos()
```c
void initServos()
{
  int currentPin = pinOffset;

  for (int i = 0; i < sizeof(servos) / sizeof(servos[0]); i++)
  {
    servos[i].attach(currentPin);
    currentPin++;
  }
}
```
This function initializes all Servos by looping through the ```servos``` array and attach each Servo to their designated pin. The designated pin is reliant on the ```pinOffset``` variable, which dictates which pin the first Servo is allocated to.

## restorePos(int posArr[])
```c
void restorePos(int posArr[])
{
  for (int i = 0; i < sizeof(servos) / sizeof(servos[0]); i++)
  {
    servos[i].write(posArr[i]);
    servos_currPos[i] = posArr[i];
  }
}
```
This function quickly restores the position of the Servos by iteratively writing their position to be equal to the position in the given ```posArr```, while also setting the ```servos_currPos``` array to reflect upon the new positional array.