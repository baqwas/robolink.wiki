## PID Controller
The following scripts serve as test examples for the individual facets of flight control:
* testPID

### testPID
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