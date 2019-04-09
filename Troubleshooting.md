TROUBLESHOOTING:
In the event the red LED is on, or the data output from the device is not written to the SD card or broadcast over WiFi, the following troubleshooting can be performed. This requires access to a serial port communication tool such as Putty, Realterm, or any other (there are many). 
1)	Connect the device to a computer USB port using the supplied micro-USB cable.
2)	Turn the device power on
3)	Search the Windows device tree or Unix/Linux tty port listing for the recently attached com port
4)	Open a connection using Putty/Realterm/etc with a baud rate of 115200, and implicit carriage returns turned on (only sending /n). Device should not be connected via WiFi!
 
a.	Device should show disconnected, else WiFi chip is likely corrupted/broken
b.	Time should show the year 2015 if any connection to the GPS chip exists. With a single satellite it should update to the current time (typically in less than 60 seconds with a clear view of the sky). If the time reads zero, the GPS chip has failed. If the time updates, but no further GPS lock is obtained, there may be jamming sources in action, or damage to the circuit board.
c.	IMU alive = 1, meaning the IMU chip has correctly authenticated. If it reads 99, then the chip has failed.
d.	Master counter should begin incrementing within 30 seconds of power on, else the onboard code has become corrupted
e.	Euler angles should be relatively consistent when device is motionless on the table, else, if the gyro values are greater than ~3-4, the EKF is having trouble. Power cycle the device and try again.
f.	If the gyro values are significantly higher than 5 (continuously) the gyro bias is incorrect. Try power cycling. If that fails, it is likely the gyro has failed and must be serviced.
g.	Similarly, if the acceleration readings are significantly different than 1000 mG while stationary, power cycle, and if the problem persists, the IMU requires service.
h.	The magnetometer readings can be drastically affected by stray magnetic fields and should be taken with a grain of salt. If however, they do not fluctuate as the devices is rotated, the IMU likely requires attention.
i.	Pressure sensor alive = 1 means the pressure sensor has been correctly initialized, 99 means the calibration constants are faulty (bad sensor) and will require service.
j.	Similarly, the temperature should be higher than ambient, but not excessively so. The boards typically average about 10 C above ambient when not in direct sunlight. If the sensor is reading significantly higher, disassemble and see if the board is warm to the touch, as a power fault may be occurring. If the board is hot, or the battery is swollen, power off immediately and seek service.
k.	GPS status indicators should be assessed with a clear view of the sky. Typically, on a sunny day, 10-15 satellites from multiple constellations should be visible. Else, if the time is accurate, and no lock is gained, there is likely to be a source of jamming nearby, or the GPS chip has failed.
l.	Glitches should be below 100. If it is steadily incrementing, then one or more sensors are likely faulty and will require detailed debugging. 
m.	Mode should be 1-2 for 2-D and 3-D operation. Zero means the sensors failed to initialize. Power cycle. 
n.	With an SD card mounted, the SD present and mounted should both be -1. If the card is inserted and SD Card Present is -1, and SD Card Mounted is something other than -1, the card may be corrupt, reformat as FAT32 and try again. 
o.	With the card inserted, the File Open should show which file is currently being written to, else, if it is incrementing continuously, the SD card has failed to initialize correctly, and should be reformatted or swapped with a different card. 
p.	The SD glitch counter will increment when writing to the card is interrupted. With a low-quality (sub class 10 card), this will rise rapidly, and the saved data will be patchy. Swap for a true class 10 card. It is normal to see ~10 glitches/hr with a good card.
