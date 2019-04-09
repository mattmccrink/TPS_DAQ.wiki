CONNECTING VIA MAVLINK CAPABLE RECEIVER
Mavlink data is available via TCP WiFi connection. Common viewers are Qgroundcontrol and Mission Planner, though the open source nature of Mavlink would support any flavor of receiver. 
1. The WiFi switch must be placed in the center location (labeled M on the device) and the computer connected to the IMU_x hotspot (x corresponding to the number listed on the particular device). 
1. The WiFi password is qwerty123
1. A TCP connection must be established via capable ground station receiver on the same network as the WiFi connection. The address is 192.168.0.1, port 49000
1. Once a connection has been established, the following Mavlink packets will be sent:

#0 – HEARTBEAT
The heartbeat message shows that a system or component is present and responding. The type and autopilot fields (along with the message component id), allow the receiving system to treat further messages from this system appropriately (e.g. by laying out the user interface based on the autopilot).

|Field Name|	Type|	Values|	Description|
|:---:|:---:|:---:|:---|
|type|	uint8_t|MAV_TYPE|Type of the system (quadrotor, helicopter, etc.). Components use the same type as their associated system.|
|autopilot|uint8_t|MAV_AUTOPILOT|Autopilot type / class.|
|base_mode|uint8_t|MAV_MODE_FLAG|System mode bitmap.|
|custom_mode|uint32_t||A bitfield for use for autopilot-specific flags|
|system_status|	uint8_t|MAV_STATE|System status flag.
|mavlink_version|uint8_t|_mavlink_version|MAVLink version, not writable by user, gets added by protocol because of magic data type: uint8_t_mavlink_version|

#1 – SYS_STATUS
The general system-state. If the system is following the MAVLink standard, the system state is mainly defined by three orthogonal states/modes: The system mode, which is either LOCKED (motors shut down and locked), MANUAL (system under RC control), GUIDED (system with autonomous position control, position setpoint controlled manually) or AUTO (system guided by path/waypoint planner). The NAV_MODE defined the current flight state: LIFTOFF (often an open-loop maneuver), LANDING, WAYPOINTS or VECTOR. This represents the internal navigation state machine. The system status shows whether the system is currently active or not and if an emergency occurred. During the CRITICAL and EMERGENCY states the MAV is still considered to be active, but should start emergency procedures autonomously. After a failure occurred it should first move from active to critical to allow manual intervention and then move to emergency after a certain timeout.

|Field Name|	Type|	Units|	Values|	Description|
|:---:|:---:|:---:|:---:|:---|
|onboard_control_sensors_present|	uint32_t||MAV_SYS_STATUS_SENSOR|Bitmap showing which onboard controllers and sensors are present. Value of 0: not present. Value of 1: present.|
|onboard_control_sensors_enabled|	uint32_t||		MAV_SYS_STATUS_SENSOR|Bitmap showing which onboard controllers and sensors are enabled: Value of 0: not enabled. Value of 1: enabled.|
|onboard_control_sensors_health|	uint32_t||		MAV_SYS_STATUS_SENSOR|Bitmap showing which onboard controllers and sensors are operational or have an error: Value of 0: not enabled. Value of 1: enabled.|
|load|	uint16_t|	d%||	Maximum usage in percent of the mainloop time. Values: [0-1000] - should always be below 1000|
|voltage_battery|	uint16_t|	mV||		Battery voltage|
|current_battery|	int16_t	|cA||		Battery current, -1: autopilot does not measure the current|
|battery_remaining|	int8_t|	%||		Remaining battery energy, -1: autopilot estimate the remaining battery|
|drop_rate_comm|	uint16_t|	c%||		Communication drop rate, (UART, I2C, SPI, CAN), dropped packets on all links (packets that were corrupted on reception on the MAV)|
|errors_comm|	uint16_t|||			Communication errors (UART, I2C, SPI, CAN), dropped packets on all links (packets that were corrupted on reception on the MAV)|
|errors_count1|	uint16_t|||			Autopilot-specific errors|
|errors_count2|	uint16_t|||			Autopilot-specific errors|
|errors_count3|	uint16_t|||			Autopilot-specific errors|
|errors_count4|	uint16_t|||			Autopilot-specific errors|

#24 – GPS_RAW_INT
The global position, as returned by the Global Positioning System (GPS). This is NOT the global position estimate of the system, but rather a RAW sensor value. See message GLOBAL_POSITION for the global position estimate.
Field Name	Type	Units	Values	Description
time_usec	uint64_t	us		Timestamp (UNIX Epoch time or time since system boot). The receiving end can infer timestamp format (since 1.1.1970 or since system boot) by checking for the magnitude the number.
fix_type	uint8_t		GPS_FIX_TYPE
GPS fix type.
lat	int32_t	degE7		Latitude (WGS84, EGM96 ellipsoid)
lon	int32_t	degE7		Longitude (WGS84, EGM96 ellipsoid)
alt	int32_t	mm		Altitude (MSL). Positive for up. Note that virtually all GPS modules provide the MSL altitude in addition to the WGS84 altitude.
eph	uint16_t			GPS HDOP horizontal dilution of position (unitless). If unknown, set to: UINT16_MAX
epv	uint16_t			GPS VDOP vertical dilution of position (unitless). If unknown, set to: UINT16_MAX
vel	uint16_t	cm/s		GPS ground speed. If unknown, set to: UINT16_MAX
cog	uint16_t	cdeg		Course over ground (NOT heading, but direction of movement) in degrees * 100, 0.0..359.99 degrees. If unknown, set to: UINT16_MAX
satellites_visible	uint8_t			Number of satellites visible. If unknown, set to 255

#27 – RAW_IMU
The RAW IMU readings for the usual 9DOF sensor setup. This message should always contain the true raw values without any scaling to allow data capture and system debugging.
Field Name	Type	Units	Description
time_usec	uint64_t	us	Timestamp (UNIX Epoch time or time since system boot). The receiving end can infer timestamp format (since 1.1.1970 or since system boot) by checking for the magnitude the number.
xacc	int16_t		X acceleration (raw)
yacc	int16_t		Y acceleration (raw)
zacc	int16_t		Z acceleration (raw)
xgyro	int16_t		Angular speed around X axis (raw)
ygyro	int16_t		Angular speed around Y axis (raw)
zgyro	int16_t		Angular speed around Z axis (raw)
xmag	int16_t		X Magnetic field (raw)
ymag	int16_t		Y Magnetic field (raw)
zmag	int16_t		Z Magnetic field (raw)

#29 – SCALED PRESSURE
The pressure readings for the typical setup of one absolute and differential pressure sensor. The units are as specified in each field.
time_boot_ms	uint32_t	ms	Timestamp (time since system boot).
press_abs	float	hPa	Absolute pressure
press_diff	float	hPa	Differential pressure 1
temperature	int16_t	cdegC	Temperature

#30 – ATTITUDE 
The attitude in the aeronautical frame (right-handed, Z-down, X-front, Y-right).
Field Name	Type	Units	Description
time_boot_ms	uint32_t	ms	Timestamp (time since system boot).
roll	float	rad	Roll angle (-pi..+pi)
pitch	float	rad	Pitch angle (-pi..+pi)
yaw	float	rad	Yaw angle (-pi..+pi)
rollspeed	float	rad/s	Roll angular speed
pitchspeed	float	rad/s	Pitch angular speed
yawspeed	float	rad/s	Yaw angular speed
