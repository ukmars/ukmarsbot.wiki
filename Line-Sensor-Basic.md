# UKMARSBOT Reference Pages:

## Line Sensor Basic Printed Circuit Board (PCB)
The basic line sensor circuit board for the robot implements a series of circuits that connect the various electronic parts together. These circuits and their functions are described below:

1. This circuit uses the D12 trigger signal from the Nano to switch on a transistor. This then supplies current through the limiting resistors to the LEDs that illuminate the line that is being followed and the markers at each side of the line. <br />
![](images/line-emitters.jpg)<br />

2. This circuit shows the four phototransistors that are used to measure the light returning from the illuminated board that the robot is looking down at. Series resistors are used to limit the current flowing through the phototransistors which also affects the sensitivity of the detectors. Additional resistors can be placed in the circuit by using the Line Sensor Sensitivity Adjustment Connector. Analogue values from the detectors are fed back to analogue inputs A0,A1,A2 and A3 on the Arduino Nano. <br />
![](images/line-detectors.jpg)<br />

3. This circuit takes Nano digital outputs D6 and D11 and feeds them to 2 LEDs used as indicators. these could be used for instance to indicate whether particular detectors are seeing a line or not.<br />
![](images/line-indicators.jpg)<br />

4. This part of the circuit shows the connector that is used to pass the signals to and from the main board. It is designed so that it will line up with the connector on the main board. <br />
![](images/line-connector.jpg)<br />
