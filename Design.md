**Design**

**Circuit Schematic**

Essentially, the design of the system is to use the Arduino UNO board input pins to read the voltage across the flex sensor as the flex sensor is bent to various angles. The value read will then be used to determine the appropriate signals to the be sent to the quadcopter via Bluetooth. The signals registered on the Arduino UNO board on the quadcopter via Bluetooth will then be used to determine the appropriate speed of the brushless motors.

Four of the flex sensors is assigned to each motor to increase and decrease the speed of the individual motor. One of flex sensor is assigned to switch between increasing and decreasing mode for the individual motor. The final flex sensor was used to turn off all of the motors simultaneously.

Note: The standard servo library and functions on the Arduino Library was used to varied the speed of the brushless motor.

**Flex Sensor/Bluetooth (Glove) Module**

The 6 flex sensors on the glove module were connected to 33 kOhms resistors in a simple series connection setup. The 5V Vcc on the Arduino UNO is connected to the further end of the 33 kOhms resistors and the ground on the Arduino UNO board is connected to the further end of the flex sensors. Utilizing the simple voltage division between 2 resistors in series and the variable resistance of the flex sensors, the voltage at the shared node between the 33 kOhms resistors and the flex sensors can varied through flexing of the sensors. The voltage at the shared node can be read via the input pins on the Arduino (i.e. pins A0 to A5).

![](https://github.com/Ranger76/ECE387_Final_Individual_Project_Robotic_Arm/blob/master/ECE%20387%20B%20-%20Final%20Individual%20Project%20Flex%20Sensor%20Module%20Circuit%20Diagam_bb.png?raw=true)