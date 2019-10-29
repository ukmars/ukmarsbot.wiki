# UKMARSBOT Reference Pages:

## Main Printed Circuit Board (PCB)
The main printed circuit board for the robot is designed to hold the motors, battery and all the electronic components needed to make the robot work. The board implements a series of circuits that connect the various electronic parts. These circuits and their functions are described below:

1. The brain of the robot is an Arduino Nano microcontroller. It reads the switches and sensors and uses this information to control the power going to the motors and various indicators. This circuit shows the 30 connections to the Arduino Nano and to the indicator LED on Digital pin 13. <br />

![](images/circuit-nano.jpg)<br />
2. This circuit shows the battery connector, the on off switch, the reverse polarity protection diode and the 2 resistors used to provide an input for measuring the battery voltage<br />
![](images/circuit-power.jpg)<br />

3. This resistor ladder circuit allows us to use the 4 pole on off switch and the press button tactile switch to generate 16 distinct analogue values that can be read by just one pin on the Nano and then used to select different programs or functions within them.  <br />
![](images/circuit-function-selector.jpg)<br />

4. This circuit shows the connections to the Sparkfun motor driver board. This board amplifies the small current available as an output from the microcontroller to a size which is able to power the motors. It also sets the direction in which the motor will rotate.
Inputs PWMA and PWMB take a Pulse Width Modulated(PWM) signal from the microcontroller to set the speed of the motor, whilst A1 and A2 set the direction of motor A, and B1 and B2 set the direction of motor B<br />
![](images/circuit-motor-driver.jpg)<br />

5. These two logic gates provide an inverted version of the motor direction signal so that the motor direction can be set by just one output pin from the Nano instead of needing two for each motor. The other components shown are a smoothing capacitor on the power supply for the Nano and the power supply connections for IC1. <br />
![](images/circuit-drive-inverter.jpg)<br />

6. These two logic gates on IC1 enable us to double the number of encoder pulses coming from the motors so as to increase the accuracy of the speed and position measurement.  <br />
![](images/circuit-encoder-doubler.jpg)<br />

7. These two connectors are the ones that make the connections to the motors. If you are not using encoders you only need to connect the motors to pins 5 and 6 on each of the 2 connectors <br />
![](images/circuit-motor-connector.jpg)<br />

8. This connector is used to feed power and signals to the sensor board, and to pass the returned sensor read values back to the microcontroller. Not all of the connections are needed for each sensor board <br />
![](images/circuit-sensor-connector.jpg)<br />

9. This connector is used to enable a serial signal to be passed from the microcontroller to another device. This could be a serial cable or a serial transmission module or a Bluetooth module so as to collect data from the robot for analysis on another computer.  <br />
![](images/circuit-serial-port.jpg)<br />
