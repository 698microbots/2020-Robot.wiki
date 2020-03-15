The Drive subsystem is responsible for moving the robot on the field. It is arguably the most important subsystem, as even a robot with no scoring capability can play good defense if it can maneuver well. Well-tuned and calibrated drive systems can make matches; poorly-designed ones can break seasons. **If possible, test the chassis and ensure you can drive straight before assembling the rest of the robot. It makes troubleshooting (especially mechanically) much easier.**

That being said, let's go through how our drivetrain works.
![Image of our Drivetrain](https://user-images.githubusercontent.com/20035125/76693116-4cfdaf00-661d-11ea-8cf7-5eb0aee16d01.jpg)

You can see in the back there are 4 [Falcon500](https://www.vexrobotics.com/vexpro/falcon-500) motors in two gearboxes, one for each side. While the motors in a particular side must have the same velocity because they drive the same axle, the two sides are independent and can each move at different velocities.

Our drive is what is referred to as a Differential Drive. It uses the difference (or lack thereof) in velocities to move the robot. There are other more ~[exotic](https://www.chiefdelphi.com/t/pic-versadrop-grasshopper-drive/146402)~ drivetrains, but ours is simple and has been proven to work well.

| Sided |           | Right                  |                |
|-------|-----------|------------------------|----------------|
|       | Direction | Forward                | Backward       |
| Left  | Forward   | Forward                | Turn Clockwise |
|       | Backward  | Turn Counter Clockwise | Backward       |