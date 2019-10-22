# UKMARSBOT assembly details:

## Main PCB assembly

This is the main printed circuit board top and bottom:

![](images/pcbtop.jpg)

![](images/blank.jpg =20x100)

![](images/pcbbottom.jpg =300x300)</P>


![](images/logo-400px.png?raw=true)


#### BUILD SEQUENCE

1. Solder in resistors R1 to R6 </P>
![](images/r1tor6.jpg =600x100)</P>
It is helpful if you put all of these resistors in place from the top of the board before you start to solder, as this will avoid you getting solder into the PCB holes next to the one you are soldering in. Check that you have the correct value resistors in each place before you solder them in. You may want to hold these resistors in place with some blu tack so that they do not fall out while you solder them on the bottom side of the board.
Do not worry if the ends of the resistors at the back edge of the board short out together e.g. between R1 and R2 or R2 and R3 etc up to R5 and R6, as they are connected anyway in the circuit. Clip off all the excess leads for each device as soon as you have soldered it in so that it does not get in the way of further soldering.


2. a) Solder in R7 and R8 making sure that these 10KὨ resistors which are mounted below the Arduino are close to the board</P> b) Then solder in the single row 15-way Arduino socket on the side of the motors – take care to connect all 15 pins and inspect it after soldering. A good tip is to solder just the 2 end pins first then check that it is fully seated and upright before soldering in the other 13 pins.</P>
2a) ![](images/r7r8.jpg =150x150)
![](images/blank.jpg =50x100)
2b) ![](images/socket15way.jpg =350x150)

3. a) Solder in the IC 74LS86N checking that the dot in the plastic by pin 1 and the notch at the end of the IC are at the end closest to resistors R7 and R8. You may need to bend the pins slightly inwards before it will go in smoothly</P> 3b) Then put ceramic disc capacitor c1 in between the IC and resistor R8. You may need to allow enough length in the leads so that it can bend partly over R7 and R8 so that it stays below the level of the top of the Arduino connector.</P>
3a ![](images/ic74ls86n.jpg =300x150)
![](images/blank.jpg =100x100)
3b ![](images/ceramiccapacitor.jpg =100x150)


4. a) Solder in the other 15 pin Arduino connector making sure it is fully seated and upright.</P> b) Then solder in the tactile switch S2 – It should only fit one way – and then the 4-way DIPs switch S4</P>
4a) ![](images/second15way.jpg =240x120)
![](images/blank.jpg =50x50)
4b) ![](images/switchs2s4.jpg =200x120)


5. Add the two 6-way pin header connectors for the motors and the 14-way connector for the sensors. Placing the PCB down on a flat surface will help to get them seated fully while you solder these and the next ones in. You can either use pin headers (cut to length from a 36-way strip) or single row sockets as used for the Arduino (also cut to length from a 15-way item). If you are not using encoders on the motors you only need two 2-way headers soldered into teh holes adjacent to where it says M1 and M2

6. Add the 4 way pin header connector at the edge of the board next to R7 and R8 for the serial connection. Then solder the battery connector lead into the main PCB next to the on/off switch, with the positive red lead into the centre one of the 3 holes marked + and the negative black lead into either of the two side ones marked -

7. Add the miniature 3 pin slide switch used to switch the robot on and off – Yours may look slightly different to the one I have used, but as long as it is soldered into the 3 holes marked S1 that will be OK. </P>
![](images/onoffswitch.jpg =130x100)

8. If your motor driver board or Arduino Nano does not have the headers soldered onto them do this now. Make sure that the short side of the pins are soldered onto the top side of the boards so that the black spacer and long pins are on the rear side of the board where there are no components.

9. a) Solder the motor driver board onto the main PCB so that the yellow tantalum capacitor on the motor driver board is at the end closest to where the Arduino Nano will be.</P> b) Then Solder in R9 1kὨ resistor next to the motor driver board and then add a 2 or 3mm indicator LED next to R9. The long lead on the LED (the +) should be the one furthest away from R9 and closest to the word LED on the board</P>
9a) ![](images/motordriverboard.jpg =150x180)
![](images/blank.jpg =50x50)
9b) ![](images/r9andled.jpg =250x150)


10. Make up a PP6 battery connector lead with a 3 pin connector at the end with positive going to the middle pin and negative to the two end pins.


11. Plug your Arduino Nano into the two 15 pin sockets so that the USB mini connector is at the end closest to the motor driver board

12. Connect a battery to the PP6 battery connector, switch on the on/off switch and your Arduino Nano should come to life with the onboard power LED lit.
