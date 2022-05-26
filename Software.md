## Arduino IDE 
For ease, download the Arduino IDE via either the Microsoft store, or via [Arduino](https://www.arduino.cc/en/software). 

## Libraries 
Before starting with copying the code, please install the following libraries: 
[esp32 by Espressive](https://github.com/espressif/arduino-esp32) - this one allows you to send the code to your ESP32 DevBoard
[esp SoftwareSerial by Dirk Kaar](https://github.com/plerup/espsoftwareserial/) - allows for serial connection 
[MD_YX5300 by Marco](https://github.com/MajicDesigns/MD_YX5300) - for the MP3 player
[OOCSI by Mathias Funk](https://github.com/iddi/oocsi-esp) - for TU/e students who want to see their data in Data Foundry

This can be done via the library manager, but for certainty, check the respective GitHub page of the library. 

## Code 

### Main code 
EP-Sleepy_arduino is the main code, it contains the code to control all the components. When opened in Arduino, it should look like this: <br> 
![image](https://user-images.githubusercontent.com/46523801/170579558-77f36e9e-5af9-44b3-976c-b222fc1b3be3.png)


### Test code 
Each of the code named ...-check_code is made to test a certain part of your hardware. You can use them if anything seems off or if you want to check your hardware for any faults (after using the multimeter, of course) 

#### Common problem: Wiring 
Please check how you wired your buttons and the corresponding lights and change them in the code. 
For the buttons, look at the Buttons tab and change the pins as shown in the images below. 
<br> 
![image](https://user-images.githubusercontent.com/46523801/170579628-3bd2aeef-9f17-489a-a2e8-a9e651a004f2.png)

For the LEDs, check to which of the connections on the shift register you connected the LED. 
Preferably this is: 
Q1 = start button light 
Q2 = answer button light 1
Q3 = answer button light 2 
Q4 = answer button light 3 
Q5 = answer button light 4 
Q6 = answer button light 5 

If you did not wire the system like this, please make your own comprehensible list. 
The meaning of these Q1 to QH is the bit number the shift register uses for that LED. 
For example: if the start button must be switched on, Q1 must be set to high = 1. The byte that is then sent is 0b01000000, which turns on the 2nd pin, Q2. If you want to turn all the lights off, send 0b00000000, all on = 0b11111111. For more information on how this works, please take a look at [this tutorial](https://learn.sparkfun.com/tutorials/experiment-guide-for-the-johnny-five-inventors-kit/experiment-13-controlling-leds-with-a-shift-register). 

#### Common problems: Serial monitor 
If you see seemingly random signs on your serial monitor, you are at the wrong baud rate, you can adjust it at the bottom right, it should be the same as stated in the code. 

#### Common problems: Wifi not connecting
If you are using this system for the first time, you can, in the main code, comment out the OOCSIInitialization(); and the full OOCSI tab to prevent this error. Later, if you want your data to send anywhere, you can uncomment it and add your network code and password to the OOCSI tab. 


### h.files
The .h files are the setup files, showing the steps the code takes. Think of it as a rough sketch of the final Arduino code. You can ignore them for your project. 
