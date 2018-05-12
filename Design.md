**Design**

**Circuit Schematic**

Essentially, the design of the system is to use the Arduino UNO board input pins to read the voltage across the flex sensor as the flex sensor is bent to various angles. The value read will then be used to determine the appropriate signals to the be sent to the servo motors. The signal sent will determine the appropriate actuation of the servo motors.

Two of the flex sensors are used to each control a high torque motor that is capable of carrying higher loads than standard servo motors. These servos are connected to the main parts of the arm to support the heavier torque seen at this connection. One of flex sensor is assigned to control a gripping mechanism to enable gripping. Another flex sensor was used to control the rotation of the base platform that the robotic arm rests on. The final flex sensor was used to reverse the direction of rotation of each servo motor.

Note: The standard servo library and functions on the Arduino Library was used to varied the speed of the brushless motor.

**Flex Sensor/Bluetooth (Glove) Module**

The 6 flex sensors on the glove module were connected to 33 kOhms resistors in a simple series connection setup. The 5V Vcc on the Arduino UNO is connected to the further end of the 33 kOhms resistors and the ground on the Arduino UNO board is connected to the further end of the flex sensors. Utilizing the simple voltage division between 2 resistors in series and the variable resistance of the flex sensors, the voltage at the shared node between the 33 kOhms resistors and the flex sensors can varied through flexing of the sensors. The voltage at the shared node can be read via the input pins on the Arduino (i.e. pins A0 to A5).

**Robotic Arm Module**

The output pins (i.e. pins 6, 9, 10, and 11) was connected to the input signal pins of the servo motors and used to control the servo motors. Pin 6 was connected to a standard continuous rotation servo motor to control the rotation of the entire base platform. Pin 9 and 10 were used to control the high torque servo motors that dictates the rotation of the main 2-piece robotic arm. Pin 11 was connected to a standard servo motor to control the gripping mechanism. The Arduino Servo library functions was used to send PWM signals to control each servo motor. In order to avoid drawing too much current through the Arduino, the servo motors were powered using an 4.5V power supply separated from the Arduino power supply. 

Note: It was ensured that the Arduino and 4.5V power supply shared a common ground.

![](https://github.com/Ranger76/ECE387_Final_Individual_Project_Robotic_Arm/blob/master/ECE%20387%20B%20-%20Final%20Individual%20Project%20Flex%20Sensor%20Module%20Circuit%20Diagam_new_bb.png?raw=true)