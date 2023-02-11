PID stands for Proportional Integral Derivative and it is a control algorithm commonly used in control systems, such as motor control. The goal of PID control is to regulate the error between a desired output and the actual output of the system. In this case, PID is controlling voltage applied to a motor. The algorithm works by continuously calculating and adjusting the three components of the PID control loop: Proportional, Integral, and Derivative. These three components determine the corrective action applied to the system in response to the error, which in turn drives the actual output towards the desired output.

A good PID should reach the target value as quickly as possible, with as little overshooting and oscillation (wiggling) as possible. PID is necessary because motors cannot be perfectly accurate all the time, and the PID algorithm accounts for this error.

![PID](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/PID_varyingP.jpg/320px-PID_varyingP.jpg)

## What PID Means

### Proportional
The Proportional gain multiplies the current error (which is the difference between the target and actual output) by a constant value (kP). The P gain changes how quickly the actual value will move towards the target value, but tends to overshoot if it isn't tuned* correctly, or if it is used without Integral and Derivative.

Typically start with a number like 10 when tuning Proportional.

**\*In this case, tuning PID refers to changing the values of `kP`, `kI`, and `kD` until we achieve the result we want.**

### Integral
The Integral gain multiplies the total change in error by a constant value (kI). This I gain is then added to change the current value to the target value. The integral gain should not be used unless absolutely necessary, according to WPILib documentation. They say that: "very often, problems that can be solved with an integrator can be better solved through use of a more-accurate [feedforward](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/feedforward.html#feedforward-control-in-wpilib)."

### Derivative
The Derivative gain multiplies the change in error by a constant value (kD). Simply put, when the change in error between the current moment and previous moment is large, the D gain will be larger. As the line flattens out as it reaches closer to the target value, the D gain will become smaller. The idea is that when the error value is far away from the target value, it will try to move faster towards it. When the target value is close, we move less and less until we reach it. Derivative helps eliminate oscillations caused by tuning the Proportional gain.

**A good rule of thumb is to keep the Proportional around 100x larger than the Derivative.**

### Feedforward
The feedforward is what the computer (whatever is controlling the motor) believes the motor is. The feedforward parameters are just values that let the computer predict motor movements more accurately and compensate for them. Feedforward can be used to counteract constants like gravity if it is tuned correctly. This is because mechanisms like arms have constant values affecting them, which normally throw off PID tuning.

The last value of PID is called `kF` (feedforward constant). The point of this gain is to add a constant value to a motor. The most common use case for this value is with mechanisms that have a constant force, such as gravity, acting on them. A feedforward constant might be used for tuning a robotic arm, because gravity is contantly applied to the motor and needs to be counteracted.

## Tuning PID

#### 1. Proportional (kP)
When tuning PID, begin with Proportional. Sometimes, a good starting value for the P gain might be around 10. The Proportional applies a value that helps the actual value reach the target value. If your system aims for a target value in the 1000s, start with a P gain around `10`. Smaller target values should have a P gain that is smaller. For example, `2.5`.
#### 2. Derivative (kD)
After finding a P gain that helps reach the target value quickly, move on to Derivative. The Derivative gain helps dampen the oscillations caused by the P gain. The D gain is good to start around 100x smaller than the P gain.
#### 3. Integral (kI)
Integral gain should not be used unless the Derivative is tuned and the error reaches a constant flat value that is not the value we want. This point is when we want to start tuning the I gain. The I gain value should start very small, such as `0.0001`.

## Summary

![PID](https://www.smlease.com/wp-content/uploads/2019/09/PID-Controlller-Response.png)

_(PID graph of temperature)_

PID control is used to control motors or other devices, with three gains (Proportional, Integral, Derivative) contributing to reach the target value. Proportional (kP) adjusts speed but can overshoot, Integral (kI) adds up error but should be used sparingly, and Derivative (kD) adjusts speed based on change in error, and is recommended to be around 10x larger than Proportional (kP).

### Sources
- Nina
- Brennan
- More information can be found at the [WPILib documentation](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/pidcontroller.html).