GROUND CHECKOUT:
1. To begin, ensure the supplied lithium-ion battery is fully charged using the micro-USB port. The red charge led next to the port should illuminate when charging. If the battery has been depleted, leave the USB cord connected until the red charging light turns off.
1. Insert SD card into data logger, and make sure it is seated completely in device (there should be a click).
1. Turn on the data logger using the switch labeled power.
1. ENSURE DATA LOGGER REMAINS MOTIONLESS UNTIL BLUE/GREEN HEARTBEAT TURNS ON (SOLID OR FLASHING)!
1. It is recommended that a valid GPS fix is obtained before saving data. This is indicated by solid (no SD card present) or flashing (SD card saving data) green LED.

BEFORE FLIGHT:
1. Secure data logger to aircraft and do not move during power-up or during flight. The recommended orientation is displayed on the top of the device. Note: other orientations will work, but the data analysis will be more complex…
1. After securing the device, power it up and do not disturb during alignment (solid or flashing blue/green LED).
1. Best case, flashing green LED means data is being saved, and you have a valid GPS lock. Device will work and save data indoors with a likely flashing blue LED indicating the position data is not valid.
1. During flight, the Event button may be pressed to make note of the beginning of a flight test maneuver. This data will be written to the SD card for post-flight analysis.

AFTER FLIGHT:
1. After flight, turn the power off and remove the SD card to retrieve the data.
1. Recharge the DAQ using the supplied micro-USB cable.
1. All data files are numbered sequentially R_001.txt, R_002.txt, etc. Check the date/time stamps of the files to determine which is likely yours. Note that indoors, the date/time will not be accurate due to missing GPS information
1. Use the included scripts to decode the binary data into a Matlab structure for further processing.
 
