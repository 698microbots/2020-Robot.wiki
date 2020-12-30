## Overview
The Shooter utilizes a fly wheel to launch the power cells into the high goal. It is the final step required in order for the robot to score. It uses a single Falcon500 motor with a gear ratio of 4:7. Key aspects and variables that were designed around were back-spin, compression, and angle. **It was crucial in the prototyping phase to work out the numbers to make sure the design can actually score.** 

Because the fly wheel takes time to speed up, we believed that it was necessary to create an indexer (a motorized component independent from the intake system). With the indexer, it allowed us to stop the power cells from shooting out of the robot while the fly wheel was spinning up to the desired rpm. 

## Design
Our first design used two 775 pros geared down. The 775pros are really fast, but have to be slowed down to prevent them from stalling.

We found that replacing these with two Falcon motors (geared up) greatly improved performance. The Falcon motors have built in TalonFX motor controllers, so that is what you will see referenced in the code.

There is a bag motor controlled by a Victor SPX to kick the pieces into the flywheel (indexer).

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

```java
public Shooter() {
    shooter.configFactoryDefault();
    shooter.configSelectedFeedbackSensor(FeedbackDevice.IntegratedSensor, kPIDLoopIdx, kTimeoutMs);

    shooter.setSensorPhase(true);
    SmartDashboard.putNumber("Shoot P: ", kP);
    SmartDashboard.putNumber("Shoot I: ", kI);
    SmartDashboard.putNumber("Shoot D: ", kD);
    SmartDashboard.putNumber("Shoot F: ", kF);
  }
```
The constructor declares the sensor that the TalonFX uses, configs the factory default, and sets sensor phase to be true. 

```java
public void run(final double speed){
    
    if(pdp.getCurrent(3) < 60){
      if(CurrentCounter > 0) CurrentCounter--;
      if(CurrentCounter == 0){
        shooter.set(ControlMode.PercentOutput, speed);
      }
    }else{
      CurrentCounter++;
      if(CurrentCounter > 10)
      {
        CurrentCounter = 100;
        shooter.set(ControlMode.PercentOutput, 0.0);
      }  
    }
    SmartDashboard.putNumber("Shooter encoder: ", shooter.getSelectedSensorVelocity(0));
    SmartDashboard.putNumber("Current Counter: ", CurrentCounter); 

    shooter.configNominalOutputForward(0, kTimeoutMs);
    shooter.configNominalOutputReverse(0, kTimeoutMs);
    shooter.configPeakOutputForward(1, kTimeoutMs);
    shooter.configPeakOutputReverse(-1, kTimeoutMs);

    shooter.config_kF(kPIDLoopIdx, kF, kTimeoutMs);
    shooter.config_kD(kPIDLoopIdx, kD, kTimeoutMs);
    shooter.config_kI(kPIDLoopIdx, kI, kTimeoutMs);
    shooter.config_kP(kPIDLoopIdx, kP, kTimeoutMs);

    shooter.setInverted(true);
    shooter.set(ControlMode.Velocity, speed * 4096 / 600);
  }
```
The run method is where all the magic happens. One of the advantages/strengths of using TalonFX motors is its built-in PID control. With this, you can easily config your PID control without having to write your own PID code. The second parameter that shooter.set() takes in is typically in raw sensor units, and as a result, we converted it into rpm through a simple calculation (4096 sensor units/10ms * 1min/60s).

**PDP Current Limit**
The motivation behind the pdp current limit implementation is to ensure that the motor does not stall. When a motor is stalling, the pdp is sending the maximum amount of current the TalonFX can take in. We use this number to our advantage. As seen in the code above, the motor can only turn when the pdp sends out less than 60 Amps and currentCounter == 0. The motor is turned off when the current supplied exceeds 60 and currentCounter is greater than 10. currentCounter increases by 1 every time the current supplied exceeds 60, and once the motor turns off, currentCounter is set to 100. The reason behind this is to ensure that the exceeded current supply is only instantaneous and not brief but reoccurring. The if statement (currentCounter > 0) reflects the previous statement because it subtracts 1 from currentCounter rather than turning on the motor again. 

```java
public void norun(){
    shooter.set(ControlMode.PercentOutput,0);
  }

  public void index(double speed){
    indexer.set(ControlMode.PercentOutput , speed);
  }

  public void indexstop(){
    indexer.set(ControlMode.PercentOutput , 0);
  }

  public void getVelocity(){
    SmartDashboard.putNumber("Shooter Velocity: ", shooter.getSelectedSensorVelocity(0)* 600 / 4096);
  }
```
The rest of the methods in the subsystem are self-explanatory. The norun method turns off the shooter motor, the index method turns on the BAG motor attached to the indexer, and the index stop method turns off the BAG motor.

[Turret >](Turret)