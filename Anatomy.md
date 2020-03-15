The file system for FRC java projects is a little scattered, but the important stuff is located in [`src/main/java/frc/robot`](https://github.com/698microbots/2020-Robot/tree/master/src/main/java/frc/robot). In that folder you'll find these files:
* commands/
* subsystems/
* Constants.java
* Main.java
* Robot.java
* RobotContainer.java

[`commands/`](https://github.com/698microbots/2020-Robot/tree/master/src/main/java/frc/robot/commands) and [`subsystems/`](https://github.com/698microbots/2020-Robot/tree/master/src/main/java/frc/robot/subsystems) will be explained in detail in future pages, but all you need to know for now is that subsystems are collections of actuators that work to perform one task, say drive the robot around the field. Another subsystem may score the game element and still another may intake it. Commands are the way we can make these subsystems perform complicated, sometimes interrelated actions. One command may take joystick input and tell the drive subsystem to change its motor speed accordingly.

Let's now get into the latter four files.

[`Constants.java`](https://github.com/698microbots/2020-Robot/blob/master/src/main/java/frc/robot/Constants.java) does, quite intuitively, store constants about the robot. You can explore it yourself; most of the entries are self-explanatory. The first two sections define the ports of various actuators and sensors, the next two define PID gains, and the last describes the initial position of the robot on the field for odometry purposes.

[`Main.java`](https://github.com/698microbots/2020-Robot/blob/master/src/main/java/frc/robot/Main.java) is really a formality required by Java itself. Look in there and you'll really only find the `main()` method, which is run on startup. Generally, we don't need to touch this file.
