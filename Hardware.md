# Hardware

## Components 
To build EP-Sleepy, you need to following components: 
* 1x ESP32 WiFi en Bluetooth Board - CP2102
* 1x Mini MP3 Module YX5300 met Audio Jack
* 1x SN 74HC595N shift register
* (number of pins)x IC headers for shift register
* (number of pins)x Headers for your ESP 
* (number of pins)x Headers for your YX5300
* 6x Tactile Pushbutton Switch 4 Pin - with [colour] LED lights
* 6x 120 ohm resistor (LED)
* 6x 10k ohm resistor (buttons pull down)
* 1x perfboard of desired size (I used 9x9cm)
* #x wires - preferably coated wire 
    
## Recommended tools 
* wire cutter / stripping pliers
* scissors 
* ruler / caliper
* multimeter 
* waterproof markers / paint markers     
* soldering equipment
* de-soldering pen / wick
* solder 
* please, make sure you have good ventilation, your lungs will be grateful 

### The schematics for the system are as follows: 
![InkedEPsleepy shiftregister without sd 3_schem_LI](https://user-images.githubusercontent.com/46523801/170566201-0f17a5f5-0197-473c-a54c-f2161754261b.jpg)


<br>

## Planning

Depending on the size of the questionnaire machine you want to make, you can make a planning on how to place and solder the different components on your perfboard. I used a 9cmx9cm. This is already quite small in my experience, as it needed quite some planning to get all the wires neatly over the board with minimal cross-overs. 

The planning can be done in a similar method as shown in the image below. Simply print a dotted paper or use a bullet journal, count the number of lines on your perfboard and plan your components and most importantly the wire traces until you are satisfied. If you use double-sided perfboard, you have double the surface area to work with and with coated wire you will have less to worry about crossovers. 

### Tips
For your own ease, you can mark the pins and headers they are to be placed in on your components using a (paint) marker. Another tip, note down to which pins of your shift register (the Q0-QH) you connect your lights. This will make it easier later on to change in the code to ensure button 1 on your board is also button 1 in your code. 

![IMG_20220518_124013224_HDR](https://user-images.githubusercontent.com/46523801/170571020-4f1992d0-2e5f-4674-b1a4-02f21a30dfac.jpg)
![IMG_20220505_110933781_HDR](https://user-images.githubusercontent.com/46523801/170574325-35a0c055-60ec-457a-b994-4248ccf3c1de.jpg)
![IMG_20220505_110915150_HDR](https://user-images.githubusercontent.com/46523801/170574331-3c98e39b-6dee-43bd-9b92-8e19241fdc98.jpg)


## Soldering 

If you do not know how to solder, please ask someone you know of take a look at one of the following tutorials by instructables: 
[Soldering tutorials](https://www.instructables.com/circuits/howto/solder/) 


## Testing 

Please be sure to check if all your traces are fully connected. This is especially important to do for the traces going to the ground of the ESP. Checking can be done with a multimeter. For more information on how to do this, you can take a look at [this tutorial by instructables](https://www.instructables.com/How-To-Quickly-Find-And-Trace-PCB-Tracks-1/). 




