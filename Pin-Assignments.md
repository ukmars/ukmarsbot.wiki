# UKMARSBOT coding details:

## Arduino Nano Pin Assignments
The UKMARSBOT robot PCB assigns specific roles to most of the input and output pins. As these are fixed, it is important to use the correct pins for the assigned functions. To help in programming, these pins have been allocated meaningful names as shown below.
Include this section of Sketch code below at the start of your program to make these standard names available for use in your program

// Input pins:<br />
int lside   = A0;    // left side sensor input<br />
int rfront = A1;    //front left line sensor input<br />
int lfront = A2;    //front right left sensor input<br />
int rside   = A3;   // right side sensor input<br />
int sens1  = A4;   // unassigned sensor input 1<br />
int sens2  = A5;   // unassigned sensor input 2<br />
int fourwayswitch = A6; // input from function switch<br />
int battery = A7; // input for battery measurement<br />
int Receive	= 0; Receive pin<br />
int Transmit	= 1: Transmit pin<br />
int m1encoder1 = 2;  // motor 1 encoder 1 input interrupt pin<br />
int m1encoder2 = 4;  // motor 1 encoder 2 input<br />
int m2encoder1 = 3;  // motor 2 encoder 1 input interrupt pin<br />
int m2encoder2 = 5;  // motor 2 encoder 2 input<br />
// Output pins:<br />
int sensorLED1  = 6;   // 1st diagnostic LED on sensor board<br />
int lmotorDIR    = 7;   //Left motor dirn input 1<br />
int rmotorDIR    = 8;   //Right motor dirn input 3<br />
int lmotorPWM = 9;   //Left motor PWN pin<br />
int rmotorPWM = 10;  //Right motor PWN pin<br />
int sensorLED2  = 11;  // 2nd diagnostic LED on sensor board<br />
int trigger           = 12;  // trigger for sensor LEDs<br />
int LED13            = 13;  // ext LED Red<br />

In the void setup () section of your program also include the following section of Sketch code:<br />
  pinMode(sensorLED1, OUTPUT);<br />
  pinMode(lmotorDIR, OUTPUT);<br />
  pinMode(rmotorDIR, OUTPUT);<br />
  pinMode(lmotorPWM, OUTPUT);<br />
  pinMode(rmotorPWM, OUTPUT);<br />
  pinMode(sensorLED2, OUTPUT);<br />
  pinMode(trigger, OUTPUT);<br />
  pinMode(LED13, OUTPUT);<br />
  pinMode(m1encoder1, INPUT);<br />
  pinMode(m1encoder2, INPUT);<br />
  pinMode(m2encoder1, INPUT);<br />
  pinMode(m2encoder2, INPUT);<br />

Also include this next line in the void setup () section to allow the serial monitor to work<br />
  Serial.begin(9600);          // set up serial monitor comms on USB
