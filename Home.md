# Welcome to the arduino-arm wiki!

In this wiki, you will find an explanation on the code that builds this project.   
  
![ezgif-5-1b08758ddb](https://github.com/vincetrain/arduino-arm/assets/37345016/45797dfb-14c3-473b-b5e9-1e88758b7edf)  

### Code Explanations  
<a href="https://github.com/vincetrain/arduino-arm/wiki/Arduino">🦾 Arduino</a>  
<a href="https://github.com/vincetrain/arduino-arm/wiki/ReactJS-App">🔧 ReactJS App</a>
  
Knowledge of React.js and C will help.

Follow the steps below to run this project:
<ol>
  <li>Flash arduino-arm.ino onto your Arduino Uno R3</li>
  <li>3D print parts for the robotic arm</li>
  <li>Assemble the robotic arm, and install Servo motors to the arm and Arduino following the schematic below</li>
  <li>Power on the Arduino and connect it to your device</li>
  <li>Connect the webapp by either running it locally, or through the <a href="https://vincetrain.github.io/arduino-arm/">Github repository's page</a>, to your Arduino and enjoy</li>
</ol>

### Setting everything up

#### Parts Required
<ul>
  <li><a href="https://thangs.com/designer/HowToMechatronics/3d-model/Robotic%20Arm%203D%20Model-38899">3D printed arm parts, courtesy of HowToMechatronics</a></li>
  <li>3x MG996R Servo Motors</li>
  <li>3x SG90 Micro Servo Motors</li>
  <li>Arduino Uno R3</li>
  <li>External 5V powersupply or greater</li>
  <li>Breadboard, PCB, or another form of electronics connection</li>
</ul>

#### Schematic
![Picture of schematic](https://raw.githubusercontent.com/vincetrain/arduino-arm/main/schematic.png)

#### Default Pin Layout  
| PIN   | 5     | 6        | 7     | 8          | 9         | 10   |
|-------|-------|----------|-------|------------|-----------|------|
| SERVO | WAIST | SHOULDER | ELBOW | WRIST-AXIS | WRIST-YAW | CLAW |
