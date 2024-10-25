Adapted from [Oscar Liang](https://oscarliang.com/pid/) for self-study purposes

# Tuning PID Coefficients
## P Gain

P gain determines the intensity with which the flight controller works to correct errors. Consider P gain as a responsiveness setting.
### High P Gain
- snappy response
- feels as though rates have increased

If P gain is too high, the quadcopter tends to:
- over-correct, resulting in sharp bounce-backs during flips and rolls
- oscillations from over-corrections

### Low P gain
- sloppy
- slow response

## I Gain
A stiffness setting, it determines the flight controller’s effort in maintaining the drone’s attitude against external forces:
- wind
- off-centered CG (center of gravity)

A good value for I gain will prevent the drone from drifting.

May contribute to (slower rate than P gain):
- bounce-backs
- oscillations, although at a noticeably slower rate (lower frequency).

### Low I gain
During rapid throttle changes, the drone will experience:
- wobbles
- _nose dips_
- poor angle-holding during windy conditions
- drifty and requiring manual intervention

P gain can damper I gain induced oscillations, therefore use a ratio between P and I gains.

## D Gain

D gain acts as a damper for P gain, reducing P gain induced overshoots. Like a shock absorber dampens suspension bounce, D gain softens and counteracts oscillations caused by excessive P gain and minimizes oscillations.

### Low D gain
- significant bounce-backs after flips and rolls
- worse oscillations during vertical descents

Increasing D gain can mitigate these issues; however, excessive D gain can amplify [vibrations](https://oscarliang.com/excessive-d-gain-cause-oscillations-motor-overheat/)

## Feedforward

P gain is the primary control of the drone, but it’s often not fast enough, as it only reacts to errors, creating a delay between setpoint and gyro.

Feedforward aims to reduce this delay. Essentially, the flight controller observes how quickly you move the stick and helps initiate the quad’s movement earlier without relying on gyro data. This can significantly improve setpoint tracking. However, setting feedforward too high may cause bounce-backs at the end of flips and rolls, similar to excessive P gain.