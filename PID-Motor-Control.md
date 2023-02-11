PID stands for Proportional Integral Derivative and it is a control algorithm commonly used in control systems, such as motor control. The goal of PID control is to regulate the error between a desired output and the actual output of the system. In this case, PID is controlling voltage applied to a motor. The algorithm works by continuously calculating and adjusting the three components of the PID control loop: Proportional, Integral, and Derivative. These three components determine the corrective action applied to the system in response to the error, which in turn drives the actual output towards the desired output.

A good PID should reach the target value as quickly as possible, with as little overshooting and oscillation (wiggling) as possible. PID is necessary because motors cannot be perfectly accurate all the time, and the PID algorithm accounts for this error.

![PID](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/PID_varyingP.jpg/320px-PID_varyingP.jpg)

### Proportional
The Proportional gain multiplies the current error (which is the difference between the target and actual output) by a constant value (kP). The P gain changes how quickly the actual value will move towards the target value, but tends to overshoot if it isn't tuned* correctly, or if it is used without Integral and Derivative.

**\*In this case, tuning PID refers to changing the values of `kP`, `kI`, and `kD` until we achieve the result we want.**

### Integral
The Integral gain multiplies the total change in error by a constant value (kI). This I gain is then added to change the current value to the target value. The integral gain should not be used unless absolutely necessary, according to WPILib documentation. They say that: "very often, problems that can be solved with an integrator can be better solved through use of a more-accurate [feedforward](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/feedforward.html#feedforward-control-in-wpilib)."

### Derivative
The Derivative gain multiplies the change in error by a constant value (kD). Simply put, when the change in error between the current moment and previous moment is large, the D gain will be larger. As the line flattens out as it reaches closer to the target value, the D gain will become smaller. The idea is that when the error value is far away from the target value, it will try to move faster towards it. When the target value is close, we move less and less until we reach it. Derivative helps eliminate oscillations caused by tuning the Proportional gain.

**A good rule of thumb is to keep the Derivative around 10x larger than the Proportional.**

### Feedforward
The feedforward is what the computer (whatever is controlling the motor) believes the motor is. The feedforward parameters are just values that let the computer predict motor movements more accurately and compensate for them. Feedforward can be used to counteract constants like gravity if it is tuned correctly. This is because mechanisms like arms have constant values affecting them, which normally throw off PID tuning.

***

### Summary

![PID](https://www.smlease.com/wp-content/uploads/2019/09/PID-Controlller-Response.png)

_(PID graph of temperature)_

PID control is used to control motors or other devices, with three gains (Proportional, Integral, Derivative) contributing to reach the target value. Proportional (kP) adjusts speed but can overshoot, Integral (kI) adds up error but should be used sparingly, and Derivative (kD) adjusts speed based on change in error, and is recommended to be around 10x larger than Proportional (kP).

### Sources
- Nina
- More information can be found at the [WPILib documentation](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/pidcontroller.html).