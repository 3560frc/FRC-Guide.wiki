In this step, we will be using our drive train to move the robot!

# Boilerplate
As mentioned before, boilerplate code is essential to have basic functions of our code function, we will be modifying 2 files this time around, they should be formatted as such:

```java
// RobotContainer.java

package frc.robot;

import frc.robot.commands.ExampleCommand;
import frc.robot.subsystems.ExampleSubsystem;
import edu.wpi.first.wpilibj2.command.Command;

public class RobotContainer {
    private final ExampleSubsystem m_exampleSubsystem = new ExampleSubsystem(); // Don't worry about these, they will be replaced later
    private final ExampleCommand m_autoCommand = new ExampleCommand(m_exampleSubsystem);

    public RobotContainer() {
        configureButtonBindings();
    }

    private void configureButtonBindings() {
    }

    public Command getAutonomousCommand() {
        return m_autoCommand;
    }
}
```

```java
// commands/DriveCommand.java

package frc.robot.commands;

import edu.wpi.first.wpilibj2.command.CommandBase;
import frc.robot.subsystems.DriveSubsystem;

public class DriveCommand extends CommandBase {
    public DriveCommand(DriveSubsystem subsystem) {

    }

    @Override
    public void initialize() {

    }

    @Override
    public void execute() {

    }

    @Override
    public void end(boolean interrupted) {

    }

    @Override
    public boolean isFinished() {

    }
}
```

# Understanding Commands
The robot itself has a task list of stuff it has to do. This task list is known as the Command Scheduler, and the robot uses this list to find its purpose in life. It will go back to the start of the list and do the tasks all over again every 0.02 seconds (robots think very quickly). To add a Command to this list, we have to create a Command in the first place! 

The drive command will be used to tell the robot to actually drive!

## Initialize
This function gives instructions to the robot for it to set anything up when the command is first added to the list. This won't be relevant for our drive command, but it can be useful in making sure some parts of the robot are primed to do something.

## Execute
Every time the robot comes back to the Command on its list, it will perform this action. For our drive command, this will be updating the speeds of the left and right sides.

## End
When the command is taken off the list, this will active. We can use this to deactivate any parts on the robot that were activated before. For our drive train, this will be stopping all the motors to ensure the robot stops moving.

# Adding the Code
As before, Final code on top, explanation beneath!

## File: RobotContainer.java

```java
package frc.robot;

import frc.robot.commands.DriveCommand;
import frc.robot.commands.ExampleCommand;
import frc.robot.subsystems.DriveSubsystem;
import frc.robot.subsystems.ExampleSubsystem;
import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj2.command.Command;

public class RobotContainer {
    private final ExampleSubsystem m_exampleSubsystem = new ExampleSubsystem();
    private final ExampleCommand m_autoCommand = new ExampleCommand(m_exampleSubsystem);

    private DriveSubsystem drive = new DriveSubsystem();
    private XboxController controller = new XboxController(1);

    private DriveCommand driveCommand = new DriveCommand(drive, controller);

    public RobotContainer() {
        configureButtonBindings();

        drive.setDefaultCommand(driveCommand);        
    }

    private void configureButtonBindings() {
    }

    public Command getAutonomousCommand() {
        return m_autoCommand;
    }
}
```

```java
    private DriveSubsystem drive = new DriveSubsystem();
    private XboxController controller = new XboxController(1);

    private DriveCommand driveCommand = new DriveCommand(drive, controller);
```
This bit of code is used to add all the subsystems and parts I need to control the robot into the container. I then use those to create the DriveCommand that I will add to the Command Scheduler.

```java
    public RobotContainer() {
        configureButtonBindings();

        drive.setDefaultCommand(driveCommand);        
    }
```

This is the Constructor is where we will add the button commands (when we create them), but we are also adding a `.setDefaultCommand` function. What this function does is that it will automatically schedule some command by default if the subsystem it is attached to isn't doing anything else. This is perfect for our use case since we might want to use the drivetrain in some other command, but we always want to be driving the robot when we aren't doing something else.


## File: DriveCommand.java

```java
package frc.robot.commands;

import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj.GenericHID.Hand;
import edu.wpi.first.wpilibj2.command.CommandBase;
import frc.robot.subsystems.DriveSubsystem;

public class DriveCommand extends CommandBase {
    private XboxController controller;
    private DriveSubsystem drive;

    public DriveCommand(DriveSubsystem subsystem, XboxController xbox) {
        controller = xbox;
        drive = subsystem;
        addRequirements(subsystem);
    }

    @Override
    public void initialize() {

    }

    @Override
    public void execute() {
        double leftSpeed = controller.getY(Hand.kLeft);
        double rightSpeed = controller.getY(Hand.kRight);

        drive.tankDrive(leftSpeed, rightSpeed);
    }

    @Override
    public void end(boolean interrupted) {
        drive.stop();
    }

    @Override
    public boolean isFinished() {
        return false;
    }
}
```

```java
    private XboxController controller;
    private DriveSubsystem drive;

    public DriveCommand(DriveSubsystem subsystem, XboxController xbox) {
        controller = xbox;
        drive = subsystem;
        addRequirements(subsystem);
    }
```
I am creating variables that point to the subsystems created in RobotContainer (that will be used as parameters), and I am also settings those values to the parameters.

In English: You can imagine the parameters to be addresses. So I get an address to the drive subsystem and xbox controller when I add them as parameters to my function. In my code, I am essentially saving these addresses so I can use them later in the code. So the address for the param `subsystem` gets assigned to the variable `drive`. When I use the `drive` variable, Java will route a path to the initial address given by the function, and use the object at that location. 

In the end, I am letting the robot know that this function requires the use of the drive subsystem, and providing the address I got as my parameter.

```java
    @Override
    public void initialize() {

    }

    @Override
    public void execute() {
        double leftSpeed = controller.getY(Hand.kLeft);
        double rightSpeed = controller.getY(Hand.kRight);

        drive.tankDrive(leftSpeed, rightSpeed);
    }

    @Override
    public void end(boolean interrupted) {
        drive.stop();
    }
```

I don't need to warm anything up / initialize anything when I start my drive command. For the execute function, I will get the vertical value of each joystick. These values will be given as percents too! 100% Up will be 1, 33% down will be -0.33, and so on and so forth. This perfectly matches with the speed values expected by the drive subsystem, so I am just passing them in after reading from the controller. When I end the function, I want to stop all the motors.

By the way, the `@Override` tags are needed since we are overriding a function in the base class, review some Java if you are confused about that!

```java
    @Override
    public boolean isFinished() {
        return false;
    }
```
This function is used to let the robot know when the command should end. It returns true when it should stop... **We never need to stop driving, so this will always be false**. 

That should be it for this step. Once you have written this code, you will be ready to start driving your robot!