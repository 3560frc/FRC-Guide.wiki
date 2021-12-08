In this step, we will be creating our Drivetrain in Java. As I mentioned in the previous step, the is a type of Subsystem.

# Boilerplate
Boilerplate is often mentioned when talking about Java code. This is the minimum code you need to for your program to become functional. To use them, merely copy what is inside the boilerplate I paste below, changing the names as you need!

To create the new Drive Subsystem, create a new file called `DriveSubsystem.java` under the `subsystems` folder as shown below:
![](https://user-images.githubusercontent.com/56562649/145144792-32af6ce7-033f-4afb-897f-8db42dfdfab7.png)

Next, you want to copy paste this boilerplate code into your new Java file:

```java
package frc.robot.subsystems;

import edu.wpi.first.wpilibj2.command.SubsystemBase;

public class DriveSubsystem extends SubsystemBase {
  public DriveSubsystem() {

  }
}
```

Lets breakdown what this code is doing:
```java
package frc.robot.subsystems;
```
In java, our code is developed in packages. This line is simply saying that our code belongs to the `frc.robot.subsystems` package, and should be built together with other code in this package.

```java
public class DriveSubsystem extends SubsystemBase {
```
We are creating a class called `DriveSubsystem` that will be built on top of `SubsystemBase`. This base includes functions like `periodic()` that every subsystem must have, so we do not have to write them ourselves if we do not want to.

```java
public DriveSubsystem() {
```
This is our constructor. The code in this section will run when the `DriveSubsystem` is first created/constructed, so you will typically set-up your motors and other parts of the subsystem here.

# Adding the motors
The most important parts of a drive train are the motors that actually make it move! Motors themselves are just powered by a positive and negative terminal, so we need to find a way to control the output of power to these motors. By controlling this output, we can control the motor itself. For example, if I just plug a motor into a battery, without any control, it will go forward at 100% power. I don't normally want my robot to only move forward at 100%, so I might want to turn down the speed to 33% power, or even set the direction to reverse. To do this, motor controllers are added to the robot. They control the output of energy to the motor, effectively controlling the motor itself.

## Interfacing with Motor Controllers
Motor controllers can control the speed by taking in a percent output (remember basic math, 100% -> 1, 45% -> 0.45, -70% -> -0.7) and setting that to the motor. They are connected to the RoboRIO (computer of the robot) using a method called CAN. CAN is a network of devices, and each device is given an ID so that we can find the device in this network. The ID is typically some number, but it can change often (hint hint), so there is a *special* place we need to store the CAN ID of each motor controller.

## Installing Motor Controller Libraries
There are often 4 motor controllers on a drive train, 2 to control the left side, 2 for the right. We will be setting up our code as such. To add CAN Motor Controllers, we need to bring them from an external source into our code. This can be done pretty easily.

1. Click the WPILib Button:![WPILib Button Location](https://i.imgur.com/bnZVPZ7.png)
2. Run the command: `>WPILib: Manage Vendor Libraries`
3. Click the option: `Install new libraries (online)`
4. Add the URL: `https://maven.ctr-electronics.com/development/com/ctre/phoenix/frcjson/5.19.5-rc-2/frcjson-5.19.5-rc-2.json`
5. Press Enter and it should be installed! (Allow the build to run)

## Adding into the code
I will list the final result at the top, and explain each part of it below.

File: Constants.java
```java
package frc.robot;

public final class Constants {
    // Change values given whatever CAN IDs
    public static final int rightFrontID = 1;
    public static final int rightBackID = 2;
    public static final int leftFrontID = 3;
    public static final int leftBackID = 4;
}
```

In this code, Constants is set to be final to reduce memory waste. All values are public static such that they can be accessed anywhere within the code. Change the CAN IDs depending on whatever CAN configuration your robot may have.

File: src/main/java/frc/robot/subsystems/DriveSubsystem.java
```java
package frc.robot.subsystems;

import edu.wpi.first.wpilibj2.command.SubsystemBase;

import com.ctre.phoenix.motorcontrol.can.WPI_TalonSRX;

import edu.wpi.first.wpilibj.SpeedControllerGroup;
import edu.wpi.first.wpilibj.drive.DifferentialDrive;

import frc.robot.Constants;

public class DriveSubsystem extends SubsystemBase {
    // Replace the WPI_TalonSRX with WPI_VictorSPX, WPI_TalonFX as needed
    private WPI_TalonSRX rightFront, rightBack, leftFront, leftBack;
    private SpeedControllerGroup left, right;
    private DifferentialDrive drive;

    public DriveSubsystem() {
        rightFront = new WPI_TalonSRX(Constants.rightFrontID);
        rightBack = new WPI_TalonSRX(Constants.rightBackID);
        leftFront = new WPI_TalonSRX(Constants.leftFrontID);
        leftBack = new WPI_TalonSRX(Constants.leftBackID);

        left = new SpeedControllerGroup(leftFront, leftBack);
        right = new SpeedControllerGroup(rightFront, rightBack);

        drive = new DifferentialDrive(left, right);
    }

    public void setRight(double speed) {
        right.set(speed);
        drive.feed();
    }

    public void setLeft(double speed) {
        left.set(speed);
        drive.feed();
    }

    public void tankDrive(double leftSpeed, double rightSpeed) {
        drive.tankDrive(leftSpeed, rightSpeed);
    }

    public void stop() {
        drive.stopMotor();
    }
}
```

Let us break down the code, the imports are being used throughout the code, so I will leave that up to you to match. 

```java
private WPI_TalonSRX rightFront, rightBack, leftFront, leftBack;
private SpeedControllerGroup left, right;
private DifferentialDrive drive;
```

In this sequence, I am initializing (creating) the different components that are going to be used in this subsystem. There are 4 motor controllers used to control the 4 motors on the drive train, alongside 2 speed controller groups. The groups are used to match the speed output for the motors inside them. This means that instead of setting multiple motor controllers to the same speed, we can just set the motor controller group to that speed. Finally, there is a DifferentialDrive, which is the system being used to drive the robot.

```java
    public DriveSubsystem() {
        rightFront = new WPI_TalonSRX(Constants.rightFrontID);
        rightBack = new WPI_TalonSRX(Constants.rightBackID);
        leftFront = new WPI_TalonSRX(Constants.leftFrontID);
        leftBack = new WPI_TalonSRX(Constants.leftBackID);

        left = new SpeedControllerGroup(leftFront, leftBack);
        right = new SpeedControllerGroup(rightFront, rightBack);

        drive = new DifferentialDrive(left, right);
    }
```

In this function, I am setting the constructor for my Subsystem. If you don't know what that means, check out your online java guide on Objects. In this constructor I am creating the motor controllers by assigning a CAN ID to them. This ID was defined in the `Constants.java` file above. I am then putting these motor controllers into their respective groups. Finally I am putting them into the Differential Drive system.

```java
    public void setRight(double speed) {
        right.set(speed);
        drive.feed();
    }

    public void setLeft(double speed) {
        left.set(speed);
        drive.feed();
    }
```

In this set of functions I am setting the speed of each side of my drive train. If you recall, speed is some percentage of the power that goes to the motor. 1 (100%) being maximum forward, -1 (-100%) being maximum reverse. As such, this speed value will be sent to the motor controller group, I am calling `drive.feed()` to let the DifferentialDrive know that I updated some of the motors in the drive system. I then do the same thing for the left side in the `setLeft` function.

```java
    public void tankDrive(double leftSpeed, double rightSpeed) {
        drive.tankDrive(leftSpeed, rightSpeed);
    }
```

Here I am directly asking the Differential Drive system to move the 2 sides in a tank drive like style, allowing them to take in both speeds and control both sides. No need to update the system on this change, since it is changing itself.

```java
    public void stop() {
        drive.stopMotor();
    }
```

Here I am creating a function that can stop all the motors if I need it to (in case of an emergency or something).

**Now that I have written all my code, I have successfully created a drive train, in my code!**