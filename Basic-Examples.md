# Introduction
The following Python examples serve as introduction to programming the drone. These scripts can be run in two modes:
- Launched from the IDE
- Command line through the Python interpreter

These examples do not generally require any input data. In order to derive a better feel for the operations in these scripts, one should parametrically change the values of the variables to examine their corresponding effects.

Some examples may require re-positioning the drone:
- position the drone on different color tiles in the sequence prompted by the script
- change the heading direction of the stationary drone to observe changes in yaw readings

The name of the Python script file follows immediately after the correspond section header.

## First Flight
_firstflight.py_
The steps are:
- Drone paired
- Drone takeoff
- Drone hovers
 - The hover period is a variable, `hoverperiod`, that may be changed for successive runs to understand the latency in completing certain operations. If a meaningful delay period is not introduced after some commands, then the command(s) that follow may not be performed correctly.
- Drone lands
- Drone connection closed

## Calibrate Color
_calibratecolor.py_
The script prepares a color dataset for the following colors:
<span style="color:green">green</span>, purple, red, lightblue, blue, yellow, black, white

After the drone is paired, the drone does not take off. Instead, the user places the drone on a color tile for the program to collect sample data. At the moment, 500 samples of a single color are observed before requesting the user to place the drone on another color tile, whose name will appear in the output window of the IDE or the command line if the latter is being used. The color dataset is named `color_data`. It is used in subsequent color detection scripts.

The steps are:
- The drone is paired
- Each of the eight colors is sampled 500 times
- The color dataset is saved on the development computer with the assigned name, _viz_. `color_data`.
- The drone connection is closed

Ambient lighting has a significant effect on color detection. Many external factors can influence the Hue, Saturation and Value (HSV) data estimated by the sensor. One should not assume that the lighting tests performed in one place to compile the `color_data` dataset can be applied at competitions without further testing. There may be differences in ambient lighting at competitions between the practice and match fields. This is a well-known situation where the only remediation is to test, test and test on-site on the day of the competition.

## Predict Color
_predictcolor.py_
This script does not require the drone to take off. Instead, the user will place the drone on the available color tiles. The output window will display the detected color.

This script uses the dataset that was calibrated in the previous example. The script performs 500 detections with 0.5 seconds between detections. Both these values can be changed in the script, if necessary.

## Piano Color
_pianocolor.py_
This example is simply a demonstration of the possibilities - a color is detected and a corresponding action performed. In this example, the action is to use the drone's buzzer to play a note. Of course, during Mission operations, detecting a color tile can spawn other tasks. The following colors are in use for this example:
- green
- red
- yellow
- black

The drone does not take off in this example.

## Roll & Pitch
_rollpitch.py_
This example illustrates the flight of the drone in a square pattern. The two key sensor values for the flight in this example are pitch and roll. There are several ways to fly a square pattern with this drone, however the simplest, and most easily understood example was chosen.

This flight concept can be extended to other polygons but there are more code efficient ways to perform similar operations. Yaw was not used intentionally in this example.

## Yaw Throttle
_throttleyaw.py_
Again, a very simple example to illustrate pitch and throttle speeds. The important point to bear in mind is that a call to the move() function is necessary for the values of pitch and throttle to have a visual effect.

## Gyro Angles
_gyroangles.py_
This example is an introduction to basic operators using the gyroscope using:
- non-flight manual operations to view sensor readings
- programmed near precise turns; "near" because better precision methods will be examined in later examples

In the first part of the example, the drone does not take off. The user changes the orientation of the drone in 3D space manually and observes the reported values.

In the second part of the example, the drone performs a ninety-degree turn.

## Range Front
_rangefront.py_
In this example, the drone flies forward. If it detects an obstacle based on distance data from the front sensor, then it tries to return to the starting position before landing and closing the session. The following values may be changed to suit the needs of extensive tests:
- distance to the obstacle
- power for the forward movement
- incremental move period

## Range Below
_rangeabove.py_
This example uses the sensor at the bottom of the drone to report the current height. It is generally advisable to obtain the initial value before take off for reference purposes.

## Pressure Altitude
_pressurealtitude.py_
The height of the drone can be estimated from the barometric pressure. The initial pressure for a relative elevation of 0 is set. Thereafter, the data from the pressure sensor is applied to estimate the height of the drone even when the drone is not flying.