After your flight testing, the data is retrievable from the SD card using the supplied Matlab scripts (in the compressed file Data_Parsing.zip). The data is written in binary, so it is not directly viewable using notepad! Use the Run_file.m function to read in the binary file and return a structure containing all measurements properly scaled to engineering units (SI only).  Note, you will need to provide the path to your data file as an absolute location (i.e. C:\Documents\My data\etc\R_001.txt) or make sure it is in the same folder as the Run_file.m and other functions included in the zip file.

Run_file.m contains sample plotting codes to demonstrate how to work with Matlab structures. A detailed list of the output variables is given in the DAQ_DATA_PARSER.m file. Most variables are self-evident, being in the format source_component_unit (i.e. GPS_lat_deg is the GPS provided latitude in degrees, and gyro_rps is the gyroscope X,Y,Z readings in radians/second). The parameters list is given in the following table.

**Data description:**

|Variable|Description|
|:---:|:---:|
|time_s|            -> Master time vector in seconds, spacing corresponds to 128Hz sample time|

GPS_valid         -> Index of valid GPS signals at the true 4 Hz spacing

GPS_lat_deg       -> GPS latitude in degrees sampled at 4 Hz. To plot, use plot(sensors.GPS_lat_deg(sensors.GPS_valid)) or plot(sensors.GPS_lat_deg,'ro')

GPS_lon_deg       -> GPS longitude, same caveats as GPS_lat_deg

GPS_h_msl_m       -> GPS height in meters MSL, same caveats as GPS_lat_deg

GPS_v_mps         -> GPS ground speed in m/s, same caveats as GPS_lat_deg

GPS_head_deg      -> GPS heading REFERENCED FROM 0-360 deg (360=North), be careful! Same caveats as GPS_lat_deg

GPS_satellites    -> GPS satellites visible, normally ~10-15, less in enclosed spaces. Minimum 4 for 3-D fix.

GPS_fix_type      -> 1-time only, 2-2D, 3-3D, 4-3D+SBAS/WAAS

GPS_north_m       -> Calculated true North displacement from turn-on position in m, same caveats as GPS_lat_deg

GPS_east_m        -> Calculated true East displacement from turn-on position in m, same caveats as GPS_lat_deg

GPS_v_ned_mps     -> [North East Down] components of velocity in the NED frame, meters/second, interpolated

GPS_xy_acc_m      -> X-Y (i.e. North, East) position accuracy in m

GPS_z_acc_m       -> Z (i.e. Down) position accuracy in m

GPS_v_acc_mps     -> 3D velocity accuracy in m/s

GPS_head_acc_deg  -> GPS derived heading accuracy in deg, HEADING NOT ACCURATE WHEN NOT MOVING!

GPS_iTow          -> GPS Time-of-Week in ms

GPS_year - GPS_ms -> GPS UTC time components (year,month,day,hour,minute,second,millisecond)

GPS_time_UTC      -> GPS UTC time in Matlab friendly format, datetime

GPS_**_interp     -> INTERPOLATED GPS data, upsampled to 128 Hz. Useful for plotting. Be careful, there be dragons in Assuming the interpolated data has similar accuracy to the true 4 Hz data


**Sensor data**

gyro_rps          -> [x y z] Gyroscope data in the body frame, no bias removed, rad/s

gyro_bias         -> [x y z] Gyroscope bias computed by onboard Kalman filter. May be corrupt if extreme maneuvers were performed (saturation limits)
accel_mps2        -> [x y z] Acceleration data in the body frame, m/s^2

mag_uT            -> [x y z] Magnetic data in the body frame, normal to see large biases, uT

mag_bias          -> [x y z] Magnetic bias, perform 360 degree rotation to lock in

p_pa              -> Temperature compensated barometric pressure in Pa

p_ref_pa          -> Reference pressure (in Pa) to align GPS and barometric altitudes. AKA altimeter setting assuming standard atmosphere. 

temp_C            -> Temperature in C, NOT GOOD IF ABOVE 60 C, battery damage can occur

p_alt_m           -> Computed pressure altitude in m using reference pressure listed above, no good if reference pressure is off (bad GPS readings)

quaternion        -> Attitude quaternion [R V[3]] 

euler             -> [roll(x) pitch(y) yaw(z)] in rad. Right-handed coordinate system

vel_INS_mps       -> Inertial velocity in NED frame, [North East Down] m/s. Bad INS alignment can quickly distort these values, needs robust GPS lock

pos_INS_mps       -> INS position in NED frame, expressed as displacement in m [North East Down], again, bad alignment, bad data.

event_index       -> Index of marker button presses, useful for finding specific maneuvers
