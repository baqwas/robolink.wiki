## PID Controller
The following scripts serve as test examples for the individual facets of flight control:
* [testPID](#testPID)
* [Move Delta XY](#MoveDeltaXY)

### <a id="testPID">testPID</a>

_testPID.py_ 

This script is a simple implementation of PID Control algorithm applied to maintain a stable hover altitude. The key points are:
- _Tuning the PID Gains_:
  The K<sub>p</sub>, K<sub>i</sub>, and K<sub>d</sub> gains need to be tuned carefully to achieve stable and responsive control.
- _Time Step_:
  The &Delta;t parameter in the calculate_output method represents the time interval between control cycles. It is important to choose an appropriate value to ensure accurate control.
- _Saturation_:
    To prevent excessive control signals, consider implementing saturation limits.
- _Integration Windup_:
    To avoid integral windup, you can limit the integral term or use anti-windup
    techniques.
    get_current_angles() is a placeholder for codrone_edu equivalent function
    set_desired_angles() should translate the control outputs into appropriate
    commands for codrone_edu methods
- _Noise Filtering_:
    If the sensor measurements are noisy, you can apply filtering techniques
    (e.g., low-pass filter) to reduce noise.
- _Real-World Considerations_:
    Real-world factors like wind, air resistance, and motor dynamics can affect the drone's behavior. You may need to adjust the PID gains and control strategy to compensate for these factors. Fortunately, these factors do not have to be considered for the present use cases.

#### Usage
The does not require any command line parameters. The following functions are performed:
- Pair drone to controller
- Takeoff
- Indefinitely maintain stable pitch, roll and yaw angles
- Exit the control loop by pressing the [Esc] key
- Land the drone
- Close the session

#### Internal Helper Functions
- PIDController class
 - calculate_output
- get_current_angles
- clamp
- set_desired_power
- low_pass_filter

#### Parametric Tuning
The initial values for the PID coefficients are listed below: (these are subject to change during testing after this page has been written)

| Attitude | Axis | Coefficient | Value |
|----------|------|-------------|-------|
| Pitch | Y | K<sub>p</sub> | 0.6 |
|  |  | K<sub>i</sub> | 3.5 |
|  |  | K<sub>d</sub> | 0.03 |
| Roll | X | K<sub>p</sub> | 0.6 |
|  |  | K<sub>i</sub> | 3.5 |
|  |  | K<sub>d</sub> | 0.03 |
| Yaw | Z | K<sub>p</sub> | 2. |
|  |  | K<sub>i</sub> | 12. |
|  |  | K<sub>d</sub> | 0. |

The dampening factor for the filter, &alpha;, is 0.8.

##### Tuning PID Coefficients
###### Proportional
The K<sub>p</sub> value applies a correction factor that is a directly proportional to the error value. However, using a high K<sub>p</sub> value will produce overcorrections, resulting in rapid oscillations for the motors.
###### Integral
The K<sub>i</sub> value prevents drifting of the drone by applying the sum of previous errors. A large K<sub>i</sub> value will cause the drone to be unresponsive to the errors. The response will be very slow in correcting the errors.

###### Derivative
The K<sub>d</sub> value reduces the oscillations caused by higher K<sub>p</sub> values. A high K<sub>d</sub> value will induce motor vibrations.

### <a id="MoveDeltaXY">Move Delta XY</a>
_move_delta_xy.py_ 

#### Purpose
Move the drone in a lateral plane in x and y axes without any input data for z axis movement

#### Parameters
* target_flow_x: distance to move in x-axis, cm unless otherwise specified
* target_flow_y: distance to move in y-axis, cm unless otherwise specified
* Kp: Proportional controller coefficient
* Ki: Integral controller coefficient
* Kd: Derivative controller coefficient
* landing: True to land drone after move, False do not land drone after move

#### Usage
move_delta_xy(50., 0., 0.5, 0.1, 0.01, True)

#### Description
A very simple PID controller is used to set movement based on the calculated roll value for movement along x-axis and the pitch value along y-axis. There is no input to change the yaw value for the z-axis.  

\begin{equation}  
u(t) = K_p e(t) + K_i \int_{0}^{t} e(\tau) d\tau + K_d \frac{d}{dt}e(t)  
\end{equation}

#### Library functions
    Drone - instantiate an entity object for the drone
    pair() - connects controller with the program. One can also set a specific USB port name.
    reset_sensor() - reset the gyro angles back to zero for roll, pitch, and yaw
    set_initial_pressure() - saves an initial pressure reading to the drone
    takeoff() - takeoff to an average height of 80 centimeters and hover
    get_position_data() - returns a list of position data for the drone
    set_roll(x) - set the roll variable. Once you set roll, you have to use move() to actually execute the movement.
    set_pitch(y) - set the pitch variable. Once you set pitch, you have to use move() to actually execute the movement.
    move() - move the drone based on the set flight variables (set_pitch, set_roll, etc)
    land() - stop all commands, hover, and make a soft landing where it is
    close()