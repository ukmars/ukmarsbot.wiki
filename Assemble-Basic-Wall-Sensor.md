# UKMARSBOT assembly details:

## Basic Wall Sensor assembly

This is the wall sensor circuit board top:

![](images/wall-sensor-top.jpg)<br />

and bottom:

![](images/wall-sensor-bottom.jpg)<br />

#### BUILD SEQUENCE

Before completing steps 1-6, study this picture of an assembled board so that you can see the orientation of the parts:

>![](images/wall-sensor-whole.png)<br />


1. Solder in emitter load resistors R9, R10, and R11 – all 33 Ὠ
Then the detector load resistors R3, R4 and R5.The value of these detector load resistors depends on the photo transistors being used as detectors. If using the BPW96B phototransistor then use three 1.8K Ὠ resistors.

2. Solder in resistors R6 390 Ὠ and R7 10K Ὠ that provide the biasing for the emitter pulse transistor.

3. If you want to use the two indicator LEDs, solder in resistors R1 and R2 both 390 Ὠ. Before you confirm these values and solder them in, check that the resistance is suitable for the LEDs that you use for LED1 and LED2. Do this by putting one resistor in series with an LED with 5V across it to check that it lights up. If using a high efficiency LED you may be able to use a larger resister of up to 1KὨ

4. Solder in Capacitor C1 100µF making sure that it is oriented correctly. The longer lead should be the positive side and the negative side should be marked on the body of the capacitor. The PCB shows a + next to the positive lead.

5. Solder in the two indicator LEDs LED1 and LED2. Make sure these are correctly oriented. The long lead on the LED should go to the hole marked A (Anode) and the shorter lead (and the side with the flat on the LED) should go to the hole marked K (cathode). Make the LEDs stand a few mm above the board by slipping a thin piece of paper between the legs of the LED between the LED and the PCB.

6. Add in emitter pulse transistor Q1. Correct orientation is essential. The transistor has a flat side which should be placed next to R6 on the PCB. This will ensue that the emitter, base and collector go correctly into the 3 holes marked e, b and c


7. Next we need to add the sensor LEDs and phototransistors. There are 3 LEDs and 3 phototransistors. The 3 LEDS (LED3, 4 and 5) are mounted on the top of the board whilst the phototransistors (T1, T2 and T3) are all mounted on the other side of the PCB to the other components.<br />
The LEDs must be mounted *before* the phototransistors or you will not be able to access the pads. Take care to make the leads long enough so that the LED body will be flush with the edge of the board:<br />
![](images/wall-sensor-above.png)<br />
The 3 LEDs are soldered in with their long leads (+ve) towards the front of the board marked a.  Once they are soldered in, put 5v and Gnd on the relevant connector pins and 5v on D12 to check that they all light up.

8. Next put in the 3 phototransistors on the bottom of the board but soldered on the top. If using the BPW96B these go with their long lead (the emitter) towards the back of the board marked E. If using another phototransistor check from the datasheet which lead is the emitter and orient them accordingly.<br />
![](images/wall-sensor-below.png)<br />
**IMPORTANT**: The leads on the phototransistors must be left long so that the device ends up flush with the edge of the PCB

8. Twelve of the 14 holes of connector J1 on the sensor board now need to be attached to a 12 core multi-way wire or by 12 connector leads to the sensor socket on the main board. You do not use the 3.3v and 5v connection at the end marked J1. These will plug in via whatever connectors you use into the group of 12 adjacent pins marked from 5v through to GND on the main PCB. The easiest solution is to use 6 Female to Female Dupont connector leads cut in half with the cut end soldered into the sensor board so that the 12 female ends plug into the Pin header on the board.

9. The sensor board is fixed to the main PCB with two M3 screws with a 10mm spacer between the main PCB and the sensor board, with the nuts on top.  These M3 screws go through the front set of two holes in the main PCB from the bottom.

Here are some views of an assembled board mounted to the robot. This one uses short DuPont leads and pin headers instead of soldering the wires to the board:

![](images/wall-sensor-isometric.png)<br />

![](images/wall-sensor-front.png)<br />
