# Configuration
You should not need to alter the program - all configuration is done through the config.xml file. It should be obvious from the sample included in the project but just to help you:
* The Hardware and Sensors sections define the pins you have connected your ICs to. The numbers are the pin numbers on the 40-pin header. Likewise for the relay drive.
* The Sensors section also defines the name of each of your sensors. As at V1.2, while it should be possible to define multiple sensors (but has not yet been tested) there is only one set temperature and calculation of heater on time. This can be expected to be addressed in some future version.
* The Display sections defines how your webpage will look. You can change the title and whether temperatures are in Centigrade or Fahrenheit (C or F in the Units field).
* The Logging section defines the interval for writing a log to the CSV file in minutes.   

I have optimised the webpages for display on a laptop - so long as you don't modify the Flask fields (in {{  }} brackets) then you could change the HTML code at will.

# Calibration
If you don't want to calibrate then ensure that CALIBRATE and MEASURED in the config xml file are identical.
Calibration assumes a static offset. This should be sufficiently accurate for the intended use as a plant propagator so long as calibration is done at a temperature close to the intended controlled temperature.