# Installation

Kicad can be downloaded here : https://www.kicad-pcb.org/download/

Once you downloaded "kicad-5.1.5_3-x86_64.exe" file, double click on it and follow the installation procedure:

1. an user dialog box will appear once you double clicked on the executable file, click on "yes"
2. a new window opens, click on "next"
3. a new dialog box appears "choose component", by default all component are selected so just click on "next"
4. a new dialog box opens, you can change the destination installation folder, or keep the default one, click on "install"
5. once the installation has ended, a new dialog box opens, click on finish

Now you can execute Kicad by double clicking on its icon on the desktop.
the main menu is displayed below:
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/kicad-interface-1.PNG)

### 1. Eeschema
It opens Eeschema to build a schematic of your electronic circuit by using components.
We will not use this part of Kicad. The electronic circuit is already created, we'll just make the routing part.
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/eeschema-interface.PNG)

### 2. symbol editor
This is a symbol editor. A symbol is like a component with input pins, output pins, etc.
![](https://github.com/isosel/meross-mkr1010/blob/master/docs/e-p-wifi/images/symbol-4002.PNG)

### 3. Pcbnew
This is the Kicad internal software that we'll use to route our components.
I'll introduce you through this software by making the routing process using kicad files available here : 
https://github.com/AIREL46/SCAO/tree/master/kicad/e-p-wifi-shield

Download all those files and put them inside a folder wherever you want, on your computer. 
Once it's done you can execute the file named e-p-wifi.pro, it'll launch Kicad