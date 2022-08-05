To build your ShockBox, you will need the following hardware:

_OEM parts from Actimetrics:_
* 16U MOUSE TEST CAGE
* MOUSE SHOCK GRID FLOOR
* PROGRAMMABLE ANIMAL SHOCKER
* CONTEXTUAL FEAR CONDITIONING ISOLATION CUBICLE

_Off the shelf parts:_
* 1x Arduino Due
* 1x audio amplifier (MAX9744) - https://www.adafruit.com/product/1752
* 2x MOSFET Relays - https://www.sparkfun.com/products/12959
* 1x level converter (BOB 12009) - https://www.sparkfun.com/products/12009
* 1x LS-241 line driver - https://www.digikey.com/en/products/detail/analog-devices-inc.-maxim-integrated/MAX204CPE%2B
* 1x DB-25 connector - https://www.amazon.com/Pc-Accessories-Connectors-Connector-20-Pack
* 1x 12V power supply
* any speaker (these work well for high frequencies: https://www.sparkfun.com/products/9151)
* 2x small infrared LEDs (any infrared LED will work)
* 1x infrared webcam - any will work, we used this one: https://www.amazon.com/gp/product/B0829HZ3Q7/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1
* small pieces of plastic as spacers 
* some 20G wires
* optional PC fan for ventilation

**Assembly:**
Wire up the electronics following this diagram:
![](https://github.com/LurLab-UCI/ShockBox/blob/main/Docs/Shock_Box_circuit%20updated.png)

it should end up looking like this:
![](https://github.com/LurLab-UCI/ShockBox/blob/main/Docs/ShockBox_wiring.png)

Here are some details about how the shocker works: https://github.com/LurLab-UCI/ShockBox/blob/main/Docs/Programmable%20Shocker%20HSCK100A%20(rev1).pdf

Cut out a hole for your speaker from one side panel and two small holes for the LEDs. We used epoxy to glue in the speaker and wire ties to secure the LEDs.
It ended up looking like this outside the box:
![](https://github.com/LurLab-UCI/ShockBox/blob/main/Docs/ShockBox_speaker_LEDs_back.jpg)

and like this inside:
![](https://github.com/LurLab-UCI/ShockBox/blob/main/Docs/ShockBox_speaker_LEDs_front.jpg)

You can add a PC fan with a switch and 12V power supply to the isolation box:
![](https://github.com/LurLab-UCI/ShockBox/blob/main/Docs/ShockBox_fan.jpg)

Finally, use plastic spacers and a few screws to attach the webcam on top:
![](https://github.com/LurLab-UCI/ShockBox/blob/main/Docs/ShockBox_camera.jpg)

**Software:**
When you are done with the assembly, load the Arduino code on the Due from here: https://github.com/LurLab-UCI/ShockBox/tree/main/Arduino and place teh MATLAB code from here: https://github.com/LurLab-UCI/ShockBox/tree/main/MATLAB in your path.

Type `SBox` in the command line and check out our operation wiki (https://github.com/LurLab-UCI/ShockBox/wiki/ShockBox-operation-GUI) page to run your experiments.
