The intake is in charge of taking in balls and storing them. It has three neo 550s controlled by 3 spark maxes

# line by line
Let's go through a line by line explanation of [Intake.java](https://github.com/698microbots/2020-Robot/blob/master/src/main/java/frc/robot/subsystems/Intake.java) 

```java


package frc.robot.subsystems;

import com.ctre.phoenix.motorcontrol.TalonFXControlMode;
import com.ctre.phoenix.motorcontrol.can.TalonFX;

import edu.wpi.first.wpilibj.smartdashboard.SmartDashboard;
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Constants;

import com.revrobotics.CANEncoder;
import com.revrobotics.CANSparkMax;
import com.revrobotics.EncoderType;
import com.revrobotics.CANSparkMaxLowLevel.MotorType;
```

Again there is nothing really important in the imports. Just importing the libraries for the spark maxes the we are using

```java
  private static Constants consts = new Constants();
  public static CANSparkMax intake = new CANSparkMax(consts.intake, MotorType.kBrushless);
  public static CANSparkMax serializer2 = new CANSparkMax(consts.serializer2, MotorType.kBrushless);
  public static CANSparkMax serializer1 = new CANSparkMax(consts.serializer1, MotorType.kBrushless);
```

And again we have to create the motor controlers. Again not using static numbers like 4 but pulling numbers from constants. Java

This method just takes in a speed and sets the intake motors to that speed. 

This one is the same but sets it to - 0.5

This one is just like the last two but for the serializer 




