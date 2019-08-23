# Building the Printer Firmware
## Prerequisites
* The latest version of the Arduino IDE which you can get [here](https://www.arduino.cc/en/main/software)

## Building
1. Clone or download the repo
1. Open Arduino IDE
1. Click `File -> Open` and select the Marlin.ino file located in the Marlin folder of the repo
1. Go to `Tools -> Board` and select "Arduino/Genuino Mega or Mega 2560"
1. Go to `Tools -> Processor` and select "ATmega2560 (Mega 2560)"
1. Click the check mark "Verify" button in the top left corner to verify and compile the sketch

## Uploading to your printer
1. Go to `Tools -> Port` and note which ports are already present if any
1. Plug your printer in via USB
1. Go to `Tools -> Port` and select your printer, it will be the one that was not there before or the only one there
1. Click the arrow "Upload" button in the top left corner to compile (if it has not already been compiled) and upload the sketch. When it is done, it will say "Done" on the lower left of the IDE and your printer will restart
