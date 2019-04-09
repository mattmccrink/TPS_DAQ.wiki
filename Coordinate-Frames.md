Sensors reported in body frame, X-nose, Y-right wing, Z-down, and the GPS and INS are reported in NED frame (North, East, Down), as shown below. Most sensor data is scaled to SI units (kg-m-s-rad), with the exception of the GPS latitude and longitude being left in degrees for ease of analysis. Of note, the reported altitdues are correctly representative of the Down component of NED, meaning an increase in altitude is shown as an increasingly negative number. Additionally, the GPS latitude/longitude components are based on the WGS84 model and are valid at any point on the Earth’s surface while the computed displacements (GPS_north_m) use a reference location determined at startup, and the Haversine approximation for range and bearing. Insodoing, their accuracy somewhat diminishes at great distances, or across the poles. 

[[Images/Coordinate_frame.jpg]]

FIGURE 1: COORDINATE REFERENCE FRAMES, BODY AND NED
