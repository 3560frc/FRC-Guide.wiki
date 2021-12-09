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
The most important parts of a drivetrain are the motors that actually make it move! Motors themselves are just powered by a positive and negative terminal, so we need to find a way to control the output of power to these motors. By controlling this output, we can control the speed and direction of the motor. 

For example, if I just plug a motor into a battery, without any control, it will go forward at 100% power. I don't normally want my robot to only move forward at 100%, I might want to turn down the speed to 33% power, or even set the direction to reverse. To do this, **motor controllers** are added to the robot. They control the output of energy to the motor, effectively controlling the motor itself.

## Interfacing with Motor Controllers
Motor controllers can control the speed by taking in a percent output (remember basic math, 100% -> 1, 45% -> 0.45, -70% -> -0.7) and setting that to the motor. They are connected to the RoboRIO (computer of the robot) using a method called **CAN (controller area network)**. CAN is a network of devices, and each device is given an ID so that we can find the device in this network. The ID is typically some number, but it can change often depending on how the device is wired (hint hint), so there is a *special* place we need to store the CAN ID of each motor controller.

## Installing Motor Controller Libraries
There will be 4 motor controllers on our drive train, 1 for each motor. The brand of controllers are **Talon SRX**. To communicate with the Talon SRX controllers, we need to download a library. This library from CTRE (the manufacturer of the Talon SRX) will contain all the code necessary to communicate with the controllers that we can use in our robot.

1. Click the WPILib Button:![WPILib Button Location](https://i.imgur.com/bnZVPZ7.png)
2. Run the command: `>WPILib: Manage Vendor Libraries`
3. Click the option: `Install new libraries (online)`
4. Add the URL: `https://maven.ctr-electronics.com/development/com/ctre/phoenix/frcjson/5.19.5-rc-2/frcjson-5.19.5-rc-2.json`
5. Press Enter and the CTRE library should be installed! (If asked, press **YES** to build the project)

## Adding into the code
I will list the final result at the top, and explain each part of it below.

### Constants.java

Open the `Constants.java` file and add the following:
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

Here, we create 4 constant values to store the IDs' for each motor. Note that you might have to change the IDs' depending on how the robot is wired.

Each value is labeled `final` to tell Java that the ID will never change when the robot is running. This lets Java use less memory to save each ID.

Each value is labeled `public static` so they can be used anywhere in our code, even outside the `Constants` class.

### DriveSubsystem.java

Open the `src/main/java/frc/robot/subsystems/DriveSubsystem.java` file and add the following:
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

First, we create 4 `WPI_TalonSRX` motor controllers variables, 1 for each motor. These variables will be initialized/set-up in the constructor later. 

Next, we create two `SpeedControllerGroup` variables for each side of our robot. Every motor in a group will run at the same speed, so instead of setting the speed for each individual motor controller, we can just set the speed for an entire group at once! These variables will also be initialized/set-up in the constructor later.

Finally, we create a `DifferentialDrive` variable. There are many drivetrain systems that you can design (DifferentialDrive, MecanumDrive, etc), and each operate in a different way. We are designing a DifferentialDrive system, so that is the variable type we use. This variable will be initialized/set-up in the constructor later as well.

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

This is the constructor for our subsystem. Here, we will setup the variables that we defined above.

First, we setup the 4 new `WPI_TalonSRX` motor controllers. When we create a controller, we must pass in the ID of the motor. This is where we use the ID that we defined in the `Constants.java` file from before.

Next, we setup the 2 new `SpeedControllerGroup`s. To create a speed controller group, we must pass in the motor controllers that we want, so we add the `leftFront` and `leftBack` motor controllers to the **left** speed group, and the `rightFront` and `rightBack` motor controllers to the **right** speed group.

Finally, we setup the new `DifferentialDrive`. To setup the the drive, we must pass in the two `SpeedControllerGroup`s that we just created.

### Public Functions
Our subsystem is now constructed! As you might've noticed, many of the variables we used were labeled as `private`. This is because we **do not** want other parts of our code to have full **direct access** over our TalonSRX controllers, speeds groups, etc. Only our subsystem should handle all that.

However, we still want other parts of our code (like our commands) to be able to control where our robot drives. This is where `public` functions come from. They allow others parts of our code to interact with our drive subsystem without having full access to the controllers and other components. This can help reduce bugs significantly since we limit how our subsystem can be interacted with.

Here is the breakdown of the public functions we created:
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

These two public functions allow other parts of the code to set the speed of each side of the drivetrain individually. If you recall, `speed` is a percentage of the power that goes to the motor. 1 (100%) being maximum forward, -1 (-100%) being maximum reverse. In these functions, the `speed` value will be sent to the appropriate `SpeedGroupController`. I am calling `drive.feed()` to make the `DifferentialDrive` aware that I updated some of the motors in the drive system. This is required for the motor safety system that the `DifferentialDrive` has.

```java
public void tankDrive(double leftSpeed, double rightSpeed) {
    drive.tankDrive(leftSpeed, rightSpeed);
}
```

This public function allows other parts of the code to set the speed of both sides of the drivetrain at once. Inside the function, we tell the `DifferentialDrive` to operate in `tankDrive` mode (which will move both sides like a tank) and pass in the left and right speeds.

Unlike the previous two functions, we are interacting with the `DifferentialDrive` rather than each individual `SpeedGroupController`. Therefore, we do not need to call `drive.feed()`, because the `DifferentialDrive` is the one updating the speed groups and is already aware of the changes.

```java
public void stop() {
    drive.stopMotor();
}
```

This public function allows other parts of the code to completely stop the drive subsystem (maybe in case of an emergency). Inside the function, we tell the `DifferentialDrive` to stop, instead of each individual speed group, therefore we do not need to call `drive.feed()` as the drive is already aware of the changes.

**Now that I have written all my code, I have successfully created a drive train!**

# Review
To help you remember the overall layout for the drive subsystem, here is a diagram that you can refer back to:
```
	+---------------------------------------------------------------------+                     
	|                                                                     |                     
	|                                                                     |                     
	|                         Differential Drive                          |                     
	|                                                                     |                     
	|                                                                     |                     
	|  +-----------------------------+   +-----------------------------+  |                     
	|  |                             |   |                             |  |                     
	|  |  Left SpeedGroupController  |   | Right SpeedGroupController  |  |                     
	|  |                             |   |                             |  |                     
	|  | +-------------------------+ |   | +-------------------------+ |  |                     
	|  | |   leftFront TalonSRX    | |   | |   rightFront TalonSRX   | |  |                     
	|  | |                         | |   | |                         | |  |                     
	|  | +-------------------------+ |   | +-------------------------+ |  |                     
	|  |                             |   |                             |  |                     
	|  | +-------------------------+ |   | +-------------------------+ |  |                     
	|  | |    leftBack TalonSRX    | |   | |   rightBack TalonSRX    | |  |                     
	|  | |                         | |   | |                         | |  |                     
	|  | +-------------------------+ |   | +-------------------------+ |  |                     
	|  |                             |   |                             |  |                     
	|  +-----------------------------+   +-----------------------------+  |                     
	+---------------------------------------------------------------------+                     
```