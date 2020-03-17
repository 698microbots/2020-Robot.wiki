## Overview
The Shooter utilizes a fly wheel to launch the power cells into the high goal. It is the final step required in order for the robot to score. It uses a single Falcon500 motor with a gear ratio of 4:7. Key aspects and variables that were designed around were back-spin, compression, and angle. **It was crucial in the prototyping phase to work out the numbers to make sure the design can actually score.** 

Because the fly wheel takes time to speed up, we believed that it was necessary to create an indexer (a motorized component independent from the intake system). With the indexer, it allowed us to stop the power cells from shooting out of the robot while the fly wheel was spinning up to the desired rpm. 

## Design

Here is our original prototype


Here is our final design 


there are a couple of key differences between the two designs:
1. Different Motor use:

## Line by Line
Let us go over line by line of the shooting subsystem [Shooter.java](https://github.com/698microbots/2020-Robot/blob/master/src/main/java/frc/robot/subsystems/Shooter.java). The goals of our shooter subsystem were to be able to easily turn on the indexer and set the fly wheel on our turret to spin a certain rpm defined by the user.

```java
package frc.robot.subsystems;

import edu.wpi.first.wpilibj.smartdashboard.SmartDashboard;
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Constants;
import frc.robot.Robot;

import com.ctre.phoenix.motorcontrol.*;
import com.ctre.phoenix.motorcontrol.can.TalonFX;
import com.ctre.phoenix.motorcontrol.can.VictorSPX;

import edu.wpi.first.wpilibj.PowerDistributionPanel;
```
We first import the necessary libraries. Most imports are pretty self-explanatory, and the only one that could stand out is the Power Distribution Panel library, which is discussed later in this section.

```java
private static Constants consts = new Constants();
public static TalonFX shooter = new TalonFX(consts.shooter);
public static VictorSPX indexer = new VictorSPX(consts.indexer);

public final int kPIDLoopIdx = 0;
public final int kTimeoutMs = 30;

public  double kF = consts.shooterkF;
public  double kD = consts.shooterkD;
public  double kI = consts.shooterkI;
public  double kP = consts.shooterkP;

public static PowerDistributionPanel pdp = new PowerDistributionPanel();
private static int currentCounter = 0;
```
Again, this section of code is pretty self-explanatory. One thing to keep in mind is that we decided to implement PID control to our shooter subsystem. The pdp and currentCounter variable will be discussed later in this section.

