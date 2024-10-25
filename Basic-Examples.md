# Introduction
The following Python examples serve as introduction to programming the drone. These scripts can be run in two modes:
- Launched from the IDE
- Command line through the Python interpreter

These examples do not generally require any input data. In order to derive a better feel for the operations in these scripts, one should parametrically change the values of the variables to examine their corresponding effects.

Some examples may require re-positioning the drone:
- position the drone on different color tiles in the sequence prompted by the script
- change the heading direction of the stationary drone to observe changes in yaw readings

## First Flight
The steps are:
- Drone paired
- Drone takeoff
- Drone hovers
 - The hover period is a variable, `hoverperiod`, that may be changed for successive runs to understand the latency in completing certain operations. If a meaningful delay period is not introduced after some commands, then the command(s) that follow may not be performed correctly.
- Drone lands
- Drone connection closed

Calibrate Color
The script prepares a color dataset for the following colors:
"green", "purple", "red", "lightblue", "blue", "yellow", "black", "white"

After the drone is paired, the drone does not take off. Instead, the user places the drone on a color tile for the program to collect sample data. At the moment, 500 samples of a single color are observed before requesting the user to place the drone on another color tile whose name will appear in the output window of the IDE or the command line if the latter is being used. The color dataset is named `color_data`. It is used in subsequent color detection scripts.

Predict Color

Piano Color

Roll & Pitch

Yaw Throttle

Gyro Angles

Range Front

Range Below
