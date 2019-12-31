## step 1 : Pcbnew configuration and error fix 
Launch Kicad project named "e-p-wifi.pro".

Click on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/pcbnew-icon.PNG) to create a new pcbnew file and click on yes.

A blank pcbnew window appears. 
Click on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/net-icon.PNG) to download the netlist. Click on the folder icon, it'll open a new window, you'll see e-p-wifi.net, click on it and then click on "open".

It'll generate some errors because of footprints which are not at the right place.
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/error-netlist.PNG)
Close Pcbnew and double click on e-p-wifi.sch

Now click on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/asign-footprint-icon.PNG)

Wait for Kicad to load all the libraries. If a error message appears, close it.

Now click on preference then on configure footprint library.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/chemin-library-remplacer.PNG)

Don't change the name of the library but just change the path which is wrong, by the path of the folder where you're working in and click on "OK" then click on "apply, save schematics" and click on "OK".

Now go back to the main menu and click on the Pcbnew icon and download the netlist by cliking on the netlist icon, then click on "update PCB" and close the window then place all components to the black background withing the red cartridge.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/pcbnew-place-components.PNG) 

## step 2 : draw edges of the PCB

Specifications are as follow: (quotation in inch)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/MKR1010-shield-size.png) 

The coordinates [0:0], the grill origin, is out of the cartridge. Hence, we take [1:1] as a new grill origin to place shield edges and components regarding specifications above.

Firstly, click on "Edge.cuts" on the layer manager panel at the right. This is the layer you want to draw.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/edge-cut-selection.PNG)

Then click on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/draw-line-icon.PNG) and start by drawing the edges of the PCB. You don't need to be accurate. Just draw 4 lines. Click one time, drag your mouse to the right in order to draw a line and double click. Do it 4 times like as follow: 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/4-lines-to-be-parametred.PNG)

Now select a line like this :

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/select-a-line-and-press-E.PNG)

You have now selected a segment, then press E to open properties : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/property-of-the-selected-segment.PNG)

The TOP segment measures 2.7 inches in length, hence, coordinates are then [1:1] for the 1st point and [3,7:1] for the second one.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/segment-placed-1-1-3%2C7-1.PNG)

Repeat this step for each line.
* left line: ([1:1] [1:4,4])
* right line ([3,7:1] [3,7:4,4])
* bottom line ([1:4,4] [3,7:4,4])
* top line ([1:1] [1:3,7])

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/edge-cut-border-finished.PNG)

## step 3 : draw and place 3 rectangular holes

We need two holes for cable clamps, to maintain the battery and one hole for the digital temperature sensor cable.

Quotation in Inch

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/3-rectangular-holes.PNG)

For the 1st hole, it measures 0,1 inch in width and 0,4 inches in length. 
It is located at 0,82 inch from the center of the board horizontally and also located in the center vertically.
Coordinates are then : 
* left line: ([1+2,7/2-0,82-0,4:1+3,4/2-0,05] [1+2,7/2-0,82-0,4:1+3,4/2+0,05]) = ([1,13:2,65] [1,13:2,75])
* right line without the -0,4 : ([1,53:2,65] [1,53:2,75])
* top line : ([1,13:2,65] [1,53:2,65])
* bottom line : ([1,13:2,75] [1,53:2,75])

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/coordinates-temperature-hole.png)

Now for cable clamps, on the picture we see that its width is similar to the hole for the temperature cable but it is 0,5 inch in length.

For the hole in the midle of the board, this hole is located in the center of the board horizontally and at 0,55 inch from the center vertically.
Hence, coordinates are : 
* left line:  ([1+2,7/2-0,25:1+3,4/2-0,55-0,1] [2,1:1+3,4/2-0,55+0,1]) = ([2,1:2,05] [2,1:2,15])
* right line: ([2,1+0,5:2,05] [2,6:2,15])
* top line: ([2,1:2,05] [2,6:2,05])
* bottom line: ([2,1:2,15] [2,6:2,15])

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/coordinates-clamp-hole1.png)

For the 2nd hole at the left, we can firstly see that both holes are centered with respect to the battery position.

The midle of right hole is located at 0,57 inch from the right side of the battery, this is the same for center of the left hole, it is located at 0,57 inch from the left side of the battery.

Coordinates are then: 

* left line: ([1+2,7/2+0,57-1,94+0,57-0,25:2,05] [1,3:2,15])
* right line: ([1,3+0,5:2,05] [1,8:2,15])
* top line: ([1,3:2,05] [1,8:2,05])
* bottom line: ([1,3:2,15] [1,8:2,15])    

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/coordinates-clamp-hole2.png)   

## step 4: 7 circular holes (or mounting holes)

We need additional informations regarding the position of mounting holes... We know the location for the hole at the center of the board, its center is located at 0,651 inch from the center of the board horizontally. For other holes, we only know their location regarding the vertical center, one is located at 0.4 inch from the horizontal center and the other one is located at 0,45 inch.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/additional-info-mkr1010-location-and-holes.png)

So let's configure those holes.
With respect to the specification provided by the suppier "Util'pocket", drilling diameters are in milimeter : 
* big holes: 3,2 mm = 0,125984 inch
* small holes: 2,5 mm = 0,0984252 inch

Followinng quotations are in inch : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/mounting-hole-locations.PNG)

Holes coordinates:
* small hole top left : [1+0,225:1+3,4/2-0,4] = **[1,225:2,3]**
* small hole bot left : **[1,225:3,1]**
* small hole top right : [3,7-0,225:2,3] = **[3,475:2,3]**
* small hole bot right : [3,7-0,225:2,3] = **[3,475:3,1]**

* big hole top : [1+2,7/2+0,649:1+3,4/2-0,45] = **[2,999:2,25]**
* big hole bot : [2,999:2,25+0,9] = **[2,999:3,15]**
* big hole mid : [1+2,7/2-0,651:1+3,4/2] = **[1,699:2,7]**

Ok so let's begin placing the holes.
Start by clicking on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/circle-icon.PNG), then click on the black background within the cartridge and move out the cursor from the center to draw the circle and click again to finish the drawing. Select the circle and press E to change coordinates and diameter. You can switch from inch to milimeter by clicking on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/mm-icon.PNG) at the left. Press E again and you can parameter the radius in milimeter which is more simple and accurate.

You should have ended like this:
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/hole-location-and-placement-finish.png)

## step 5: component placement
We start with the MKR1010 footprint.
It measure 1,7 inch in length and is located at 0,085 inch from left mounting holes. It is centered vertically.

Coordinates: [1+0,225+0,085+0,7:2,7] = [2,01:2,7]

Click on the component and verify if all the component is highlighted, press R (R for rotate) until you have the +5v pad at the right.
Then press E and fill the coordinates.
You can hide nets (white links) by clicking on the chevelu icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/chevelu-icon.PNG).

You can also rotate and move the text of the component wherever you want but choose it wisely. e.g. like below: 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/mkr1010-placement.PNG)  

    
To be compliant with the schematic available at STEP 2, we gonna firstly place following components : 
* LEDs
* push button
* borniers 
* switchs
* temperature sensor

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1st-component-to-place-bornier-led-switch-sensor.PNG)

If you don't find a component on Pcbnew you can open the Eeschema file. Go on the main menu and opens e-p-wifi.sch
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.1.PNG)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.2.PNG)

When you're here, you can click on components surrounded in red, it will select and highlight the component on Pcbnew.
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.3.png)

Now you try to place each component by yourself to be compliantt with the schematic STEP 2.

For example, the temperature sensor : (quotation in inch)
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.7.temp-sensor-placement.png)
We can see that it is located at 0,7 inch from the center vertically and its left side located at 0,4+0,8 inch from the center horizontally.

We need to measure width and length of the component. For that, select the layer eco2 and click on the measure icon:

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.5quote-icon.png)

Now drag the cursor on the corner of the component like this:

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.6.find-the-sign.PNG)

Click if you see the white cross appearing and drag the cursor to the opposite side of the component.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.8.quote.png)

If you don't find the white cross, you can change the grid resolution. Right click and click on "grid" then select a lower resolution. 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.4.png)

Temperature Sensor quote : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.9.quote-temp-sensor-made.PNG)

To place the sensor, we know that T1 pins have to be at the left, T1 corresponds to pins 4, 5 and 6.

You can rotate the component to have the pin 6 at the left.

If you select the component and press E, try to fill coordinates with X = 1 and Y = 1. Let's see what happens : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.91.temp-sensor-corner.PNG)

The midle of the GND pad is the origin of the component. We need to measure the distance between the center of the GND pad and the right or left side of the component to place it correctly and to calculate compliant coordinates hirizontally.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.92.temp-sensor-measure.PNG)

### STOPPPPPPP WE MADE A MISTAKE !!!!! 

Yes i just realized that we made a big mistake !! If you want to measure the dimensions of a component, you have to measure the layer called "F.CrtYd" which is the layer that defines the occupation area of the footprint. You can see this layer for each component excepted for the MKR1010 footprint.

We need to make additional measure : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.97.measure-layer-F.CrtYd.PNG)

But now we need to mesure exactly the good distance between the center of the pin 1 GND and the right side and the left side of the occupation area layer.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.98.measure-layer-F.CrtYd-fail.PNG)

Hmmmmmmmm, after several attempts, you discover that it is very difficult isn't it? Even by changing the resolution, even by going from inch to millimeter, even by zooming... You can then use the caliper to gain precision. https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/pied-a-coulisse-icon.PNG

Click at the center of the pad GND and drag the cursor up to the border of the component : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.99.piedcoulisse-mesure-temp-sensor.PNG)

By zooming we can see that the distance between the center of the GND pad and the border of the component is about 1,8 mm exactly = 0,0708661 inch precisely 

To be honest... you don't need to be that accurate... you can take X = 1,7 and Y = 3,4 inch for the temp sensor...

Then take the component called Masse T1 and drag it next to the temperature sensor, choose your Own X but keep Y = 3,4 inch, it'll be enough.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.991.masseT1-and-temp-sensor-placed.PNG)

Now let's place other components :

For LEDs place them in this order : D1 (verte bat), D2 (Verte), D5 (jaune), D4 (rouge), D3 (bleue).

https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.992.LEDs.PNG

Ajust X and Y to have a equal distance between LEDs.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.992.LEDs2.PNG)

Continues for other components : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.993-BP-switch-placement.PNG)

Screw terminals placement next to the battery (borniers à vis) : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.993-borniers-placement.png)

Ok now it's time to find a good place for resistors and capacitors !

If you look at the Eeschema schematic, you have a preview to see which component are linked together. 

Take a look to this picture : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.994-Eeschema-1.PNG)

You can see for example that R9, R10 and C2 are connected together.

Idem for R8, R12 and C3 or for R7, R13 and C4 or for R6, R18 and C5.

Moreover, they are linked to the MKR1010. Then we can find a place next to the MKR1010 footprint.

On Pcbnew you can also see which components are linked together. Press the key X to draw a copper route and target a pin of a resistor. Don't target the GND pin. Press ESC to cancel. 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/1.995-link-between-componets.PNG)

You see that when I target a pin of R6, it targets every pins it which are linked to. 

Hence, this is a wise choice to bring them together.

Do this for each component and try to align links.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-led-resistors.PNG)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-placement-resistors-sw1-sw2.PNG)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-placement-finit.PNG)

## STEP 6 : set-up Component routing ! 

Before starting to route the components, we need to set-up the size of "Vias" and the width of tracks to be compliant with the supplier Util'Pocket. They want a minimum track width of 0.35 mm and a minimum spacing between each track of 0.35 mm to prevent the copper from coming off.

It is important to set a good width for each track, so it can handle a sufficient current. Kicad embed a tool to calculate the maximal current a track can handle. Return on the main menu and click on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/pcbcalculator-icon.PNG).

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/00-pcbcalculator-parameters.PNG)

For a track width of 0,35mm, a track can handle more than 2 Amperes which is great and sufficient enough.

But in order to make a difference between standard, +3v3 and battery tracks, we can for exemple take those values: 
* standard width track : 0,35 mm (2,05 Amp max)
* +3v3 width track : 0,45 mm (2,46 Amp max)
* battery width track : 0,7 mm (3,39 Amp max)

To set-up this parameters, click on the icon "mm" ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/mm-icon.PNG) and then click on this icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/pcb-param-icon.PNG), it'll open a new window.

Click on "class..." just under "conception rules" then click on the "+" icon to add some track class.

Set-up all parameters like this: 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-param-CI-class.PNG)

Now for each track, we have to asign a class.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-asign-class-to-tracks.PNG)

For +3V3 and GND tracks you can asign the class "+3v3"

For battery tracks which are not linked to a resistor, we have to asign the class "battery".

To find those tracks, we can go back to the Eeschema schematic.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-asign-battery.PNG)

On Pcbnew : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-name-battery-link.png)

Battery class tracks : 
* J1-Pad1
* J1-Pad2
* D1-Pad2

Once this is done, you can click on "tracks & Vias" to create some pre-defined dimensions for tracks and Vias.
Click on "+" and set-up the different dimensions then click on "ok".



Last fix to do : change the SW3 footprint ! This one is incorrect but do not panic, just select it, press E then click on "edit footprint", a new window will open. 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/00000001-sw3-edit-footprint.PNG)

What is wrong ? The pad number. 

Click on the pad number 1, it have to be highlighted like this : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-pad-highlighted.PNG)

Press E and change the pad number from 1 to 2 like this :  

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-pad-number-changed.PNG)

Click OK, save and quit the footprint editor.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-footprint-edited.PNG)

## STEP 7 : LET'S GO ROUTING COMPONENTS !!
To route components together, you can click on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/route-icon.PNG) then try to click on a pad to start drawing a track.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-route-highlight-pad.PNG)

The PCB we're routing is made of two copper layers : one above, one under. Then in case you cannot draw a track between two component because of the number of existing tracks, you can switch between the layer F.Cu (above) and the layer B.Cu (under) depending your needs by pressing the key **V**.

Same for components, if you select one, you can drop it under the board by pressing the key **F** if too much component on the face have been placed. Usefull for CMS component but not for Through-hole components as it is for our PCB. 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/baaa-press-F.PNG)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0-track-above-below.PNG)

An other way to cross a track is to place a Via. When you're drawing a track, you can press V to display a Via, you can click to place it and it will automatically change the layer.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/0.0-via-to-cross-tracks.PNG)

Now we can start routing components. We can start with those components which are stuck together : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-routage-leds.PNG)

For resistors and capacitors next to the MKR1010 module, we will make a rotation, if you try to select them all, it'll select the MKR1010 to but you don't want that so, select the MKR1010 1st and click on the key "L" to lock this component. If you try to move it, a dialog box will pop to ask you if you want move this component.

Now select the resistors and capacitors, right click, selection, selection filters : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-lock-selection-filter.PNG)

A new windows will appear, uncheck "include locked footprint" and click "ok". It will select just the components you want. 

Now press the key "R" 2 time to make a rotation of 180°.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-resistorscapa.PNG)

You can see that there is crossing white lines. We want to avoid that. Let's change resistor/capa order as follow:

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-resistorscapa2.PNG)

Much better.

Now let's route +3v3 and battery tracks.

By the way, you can ajust track position by pressing the key D when your cursor is on a track.

The result should look like this : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-update-of-the-pcb-with-3v3-battery-tracks.PNG)

and after some work : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-update-pcb2.PNG)

If you don't find pad to route, click on the chevelu icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/chevelu-icon.PNG)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-chevelu.PNG)

Almost of all white lines link GND pad. Ok, so we will setup a GROUND PLAN. This a layer of copper that will link all GND together. To do this select this icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/add-fill-area-icon.PNG)

Select the layer F.Cu

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-copper-layer-above.PNG)

And click at the top left of the pcb to surround it, a new window opens : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-property-aear-copper-plan.PNG)

Select GND and click on OK. Now try to surround the PCB like this : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-surround-pcb-gnd-plan.PNG)

When it's done, it should look like this : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaa-gnd-plan-made.PNG)

It remains about 3 white links for me which means that all GND pad are linked together. Sometime a single GROUND PLAN (copper layer) is not sufficient because of a lot of crossing track which can surround a layer of copper. So you need to remake an other Ground plan but for the layer below the PCB.

When you have finished the routing process, it should look like this : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaab-pcb-finished.PNG)

Now it's time to execute the DRC ! It will find errors like not connected pins. Click on this icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/DRC-icon.PNG)

This window will open : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaab-DRC-ok.PNG)

Click on execute DRC and if everything is OK, you should not have issues appearing on the window. It should look like the window above. Once the DRC have finished, you can click on "close".

Congratulation ! You passed well the STEP 7 ! 

## STEP 8 : Add text on the copper layer and a logo on the screen printing layer

To add a text on the copper layer, selects the layer F.Cu and click on the icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/text-icon.PNG) and the following window will open : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaab-text-parameters.PNG)

You can ajust the position and the size of the text as you want. 

Result : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaab-text-result.PNG)

When you have a ground plan, press the key "B" each time you want to make a modification on the copper layer F.Cu. 

We still did not talk about the 3D visualizer, click on "display" then "3D visualizer". 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaab-3d-visu.PNG)

Result : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaac-3d-visu.PNG)

Awesome but.. Hmmm... some weird things have appeared, the MKR1010 3D model doesn't seem to be correctly parametred... and we don't see the copper layer text... 

Ok firstly, close this window and press the key "B" on Pcbnew. It will actualize the ground plan with respect of the copper layer text. See the result : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaac-3d-visu-text.PNG)

Now it remains the 3d model failure of the MKR1010... but we will fix it later.

Let's continue by adding a logo on the screen printing layer F.Silk. (also called silkscreen layer)

Go on the main menu of kicad and Click on this icon : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaad-bitmap-icon.PNG)

This window opens : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaad-bitmap-window.PNG)

Click on "upload image/picture" at the right and choose what you want. 

Change the resolution from 120 to a higher value to reduce the size of the logo under 10mm close to 5mm.

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaae-bitmap-parameter.PNG)

Check "Pcbnew" and "Silkscreen top" and click on "export" and save the logo wherever you want on your project file.

Now on Pcbnew, click on this icon : https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/add-footprint-icon.PNG and click within the black cartridge where you want to drop your logo. A window opens : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaae-search-logo.PNG)

Search for "logo", select yours and click "ok".

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaf-logo-droped.PNG)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaf-logo-visu-3d.PNG)

Well done, you have finished the STEP 8 ! 

## STEP 9 : fix 3d model of the MKR1010

Select the MKR1010, press the key "E" and click on "3d parameter". 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaf-mkr1010-3d.PNG)

click on the trash icon ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/trash-icon.PNG) to delete the actual 3d model associated to the footprint.

Click on ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/folder-icon.PNG) and search for the good 3d model.

go here ...\KiCad\share\kicad\modules\packages3d\Connector_PinSocket_2.54mm.3dshapes (where you installed kicad)

and select "PinSocket_1x14_P2.54mm_Vertical.wrl" or the .step one 

Do it a 2nd time because you need two of it.

For each mode, try to modify/ajust coordinates.

X = +/- 10,15 mm
Y = 16,5 mm

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/eeeg-pinheader-position.PNG)

Click ok.

Press Alt + " and See :

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaah-key-3-keyboard.PNG) 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaai-3d-visu-final.PNG)

Awesome, this is the final result ! You made it, congratulation ! 

## STEP 10 : gerber files 
If you have passed all those step, congratulation. Now you have to generate gerber files. Those files will be used by supplier to produce your PCB. 

On Pcbnew, click here : ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/gerber-icon.PNG)

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaaj-tracer.PNG)

Check all layers you can see on this picture and F.Fab and uncheck "plot values..." we don't need it, we have a bill of materials. For each reference, we have a value within the BOM (bill of materials). 

The bill of material can be generated within Eeschema. Just click here : ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/icon/bom-icon.PNG)

A window opens : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaat-bom-param.PNG)

Click on "bom_sorted_by_ref" and click on generate, close. You can open the file named "e-p-wifi.xml" within your project folder with the software Microsoft Excel or OpenOffice Calc. 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/aaat-bom-excel.PNG)

Well now, to generate gerber files, click on "create drilling files", within the field "output folder", type gerber_file\ or click on the folder icon and create a new folder named gerber_file. 

Once it's done, click on "create drilling plan", "create drilling files" and "create rapport file", close and lick on "draw". Then close again.

If you want a 3d modele of your PCB, you can export a .step file by clicking on Files/export/STEP... 

Click on "export", fait few seconds and close when it's finished.

We have finished. Now you can put the gerber file into a .rar or .zip document and send it to a supplier which accept gerber files. 

For us, Util'pocket just want Kicad native files.

## STEP 11 : Non-plated Through Hole Pads

If you look at the kicad documencation here : https://docs.kicad-pcb.org/5.1.5/en/pcbnew/pcbnew.pdf

"13.8.2.3 Non-plated Through Hole Pads

Pads can be defined as Non-Plated Through Hole pads (NPTH pads).

These pads must be defined on one or all copper layers (obviously, the hole exists on all copper layers).

This requirement allows you to define specific clearance parameters ( for instance clearance for a screw).

When the pad hole size is the same as the pad size, for a round or oval pad, this pad is NOT plotted on copper layers
in GERBER files.

These pads are used for mechanical purposes, therefore no pad name or net name is allowed. A connection to a net is
not possible."

To define a pad as "Non-plated", rick click on a pad and modify parameters as follow : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/faaa-pad-non-metallised.PNG)

See the difference : 

![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/faaa-difference-de-pad-pcbnew.PNG) ![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/photo%20routage/faaa-difference-de-pad-3d.PNG)


