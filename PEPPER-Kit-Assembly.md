# Kit Assembly

![](http://imagizer.imageshack.us/v2/320x240q90/834/znl7.jpg)

The kit comes packed in two small bags. One (silver) bag contains the PCB with all SMD components already pre-assembled. The other (pink) bag contains all other components.

## Unpack and Identify All Parts
![](http://imageshack.com/a/img840/3274/v0l6.jpg)
Make sure all the parts are present. You may need the rubber band that's wrapped around the cable too!

Identify all connectors and their location on the PCB. **The screen print on the top side of the board shows exactly how the parts should be oriented**.

## Mounting the Though Hole Type Components
The RoHS compliant parts should be soldered with lead-free solder for maximum reliability. Using solder containing lead will also work but theoretically results in less quality metallurgical joints.

### Step 1 - Mount Stepper Motor Connectors
The stepper motor connectors are the six **white** 4-pin Molex headers. These should be soldered into positions J4, J5, J6, J7, J8 and J9 on the PCB. The rubber band in combination with the heat sink can be used to hold the connectors in place during soldering. Although not critical, make sure to orient the connectors properly.

|![](http://imagizer.imageshack.us/v2/320x240q90/842/lpe5a.jpg)|heatsink holds connectors down|
|---|---|
|![](http://imagizer.imageshack.us/v2/320x240q90/823/0xvue.jpg)|rubber band keeps heatsink in place|
|![](http://imagizer.imageshack.us/v2/320x240q90/829/7lsd.jpg)|side view|

First solder one pin of each connector and then check whether all connectors are aligned properly before soldering the remaining pins.

### Step 2 - Mount Boxed Header Connector
The large 16-pin **black** header connector should be mounted with the gap on the board edge side, just like shown on the print on the PCB. This orientation is important and reversal may damage the PEPPER or the BeBoPr. Hint: Having the cable plugged onto this connector while soldering will keep the connector pins in position if the connector gets too hot during soldering!

### Step 3 - Mount the Power Connector
The **green** 2-pin power connector is mounted on position J3. Make sure the orientation matches the screen print on the board. Use the two gaps in the wall and the curves on the other side for orientation. The print on the board and the picture below show the proper orientation.

### Step 4 - Mount the Electrolytic Capacitor
The elco should be mounted with the plus (long) wire in the hole that has the '+' sign nearby. The other side of the capacitor shows a large band for the negative pole. Reversing this part will have spectacular effects when you turn the motor power on. Don't do this at home!

![](http://imageshack.com/a/img823/5227/y1q3.jpg)
 
## Attach the Heat Sink

The heat sink is attached to the board with a strip of thermally conductive tape. The strip has the same size as the heat sink. Beware: The sticky material is **very** thin (0.05 mm) and can only be handled while attached to the carrier material.

### Step 1 - Clean Heat Sink
First use some alcohol (IPA or something similar) to clean the bottom side of the heat sink (the flat side) and the PCB area where the heat sink will be attached. Let the alcohol evaporate before continuing with the next step.

### Step 2 - Attach Tape to Heat Sink
Carefully peel off the yellow (thick) side of the double sided tape. Then align and attach the tape to the bottom of the heat sink.

![](http://imageshack.com/a/img843/2311/6vfp1.jpg)

### Step 3 - Place Heat Sink
Using the board edges, heat sink edges, connector J3 and the lines on the PCB for orientation, place the heat sink at the proper location. Once in the right place, gently press the heat sink onto the board.

## The Result

Congratulations, the PEPPER is now ready for use. Only the parts of connector for the extra axis remain to be attached to the fifth motor later on.

Now you can connect the PEPPER to the BeBoPr with the ribbon cable. Make sure to match the red wire on the cable with pin #1 of connector J5 on the BeBoPr! Pin #1 has a square pad on the PCB and is close to dip switch SW5.

![](http://imageshack.com/a/img820/6741/qlg9.jpg)
