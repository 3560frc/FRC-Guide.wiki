In this step, we will finish up the subsystems and commands to have the "functional robot" code from last year. After this step, we will pursue ways to improve our code sustainability and usability!

# What are we adding?
The new subsystems will consist of the intake system used to intake balls from the field, alongside a shooter mechanism. The lift mechanism, alongside pistons to lift the shooter, was never really set up in our last year, but they might be added in later steps. I will be skipping the boiler plate bit, and going directly to writing and explaining the code within the files.

# Constants.java
```java
package frc.robot;

import edu.wpi.first.wpilibj.util.Color;

public final class Constants {
    // Change values given whatever CAN IDs
    public static final int rightFrontID = 1;
    public static final int rightBackID = 2;
    public static final int leftFrontID = 3;
    public static final int leftBackID = 4;

    public static final int spinID = 5;
    public static final double minimumColorConfidence = 0.8;

    public static final class Colors {
        public static final Color Blue = new Color(0.143, 0.427, 0.429);
        public static final Color Green = new Color(0.197, 0.561, 0.240);
        public static final Color Red = new Color(0.561, 0.232, 0.114);
        public static final Color Yellow = new Color(0.361, 0.524, 0.113);
    }

    public static final int intakeID = 6;
    public static final double intakeSpeed = 0.7;

    public static final int shooter1ID = 7;
    public static final int shooter2ID = 8;
    public static final double shooterSpeed = 0.7;
}
```
I have added 3 new IDs to the constants, each for the 3 different motors used in the subsystems. I also added a speed at which I want the intake and shooter to spin at.

# Intake
Here is the code for the intake subsystem.

## File: Intake.java
```java
package frc.robot.subsystems;

import com.ctre.phoenix.motorcontrol.can.WPI_TalonSRX;

import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Constants;

public class Intake extends SubsystemBase {
    private WPI_TalonSRX intakeMotor;

    public Intake() {
        intakeMotor = new WPI_TalonSRX(Constants.intakeID);
    }

    public void set(double speed) {
        intakeMotor.set(speed);
    }

    public void stop() {
        intakeMotor.stopMotor();
    }
}
```
I only need the bare minimum for the subsystem, so I added an option to spin the motor at any speed, alongside the option to fully stop the motor when needed.

## File: IntakeCommand.java
```java
package frc.robot.commands;

import edu.wpi.first.wpilibj2.command.CommandBase;
import frc.robot.subsystems.Intake;

public class IntakeCommand extends CommandBase {
    private Intake intake;

    public IntakeCommand(Intake subsystem) {
        intake = subsystem;
        addRequirements(subsystem);
    }

    @Override
    public void initialize() {
        // Turn on the motor at 70% speed
        intake.set(0.7);
    }

    @Override
    public void execute() {
        // Don't really need to do anything *for now*
    }

    @Override
    public void end(boolean interrupted) {
        // Stop the motor
        intake.stop();
    }

    @Override
    public boolean isFinished() {
        return false;
    }
}
```
In this command, I will turn on the motor indefinitely at the speed I set in constants. When the command ends, the motor will stop moving. The goal is to set a toggle that will turn on the intake when a button is pressed, and turn off the intake when it is pressed again.

# Shooter

## File: Shooter.java
```java
package frc.robot.subsystems;

import com.ctre.phoenix.motorcontrol.can.WPI_TalonSRX;

import edu.wpi.first.wpilibj.SpeedControllerGroup;
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Constants;

public class Shooter extends SubsystemBase {
    private WPI_TalonSRX shooter1, shooter2;
    private SpeedControllerGroup shooter;

    public Shooter() {
        shooter1 = new WPI_TalonSRX(Constants.shooter1ID);
        shooter2 = new WPI_TalonSRX(Constants.shooter2ID);

        shooter = new SpeedControllerGroup(shooter1, shooter2);
    }

    public void set(double speed) {
        shooter.set(speed);
    }

    public void stop() {
        shooter.stopMotor();
    }
}
```
This is also a very barebones shooter subsystem, there are 2 motors that outtake the ball, and so I put them in the same group to match their speeds.

## File: ShooterCommand.java
```java
package frc.robot.commands;

import edu.wpi.first.wpilibj2.command.CommandBase;
import frc.robot.Constants;
import frc.robot.subsystems.Shooter;

public class ShooterCommand extends CommandBase {
    private Shooter shooter;

    public ShooterCommand(Shooter subsystem) {
        shooter = subsystem;
        addRequirements(subsystem);
    }

    @Override
    public void initialize() {
        // Turn on the shooter at some speed
        shooter.set(Constants.shooterSpeed);
    }

    @Override
    public void execute() {
        // Really nothing to do
    }

    @Override
    public void end(boolean interrupted) {
        // Turn off the shooter motors
        shooter.stop();
    }

    @Override
    public boolean isFinished() {
        return false;
    }
}
```
This command is also supposed to be toggle based, really it's just basically the same code as the IntakeCommand.

# Putting it all together
Now we can add this to our controller and use it as needed.

## File: RobotContainer.java
```java
package frc.robot;

import frc.robot.commands.*;
import frc.robot.subsystems.*;
import edu.wpi.first.wpilibj.XboxController;
import edu.wpi.first.wpilibj.XboxController.Button;
import edu.wpi.first.wpilibj2.command.Command;
import edu.wpi.first.wpilibj2.command.button.JoystickButton;

public class RobotContainer {
    private final ExampleSubsystem m_exampleSubsystem = new ExampleSubsystem();
    private final ExampleCommand m_autoCommand = new ExampleCommand();

    private DriveSubsystem drive = new DriveSubsystem();
    private XboxController controller = new XboxController(1);

    private DriveCommand driveCommand = new DriveCommand(drive, controller);

    private ColorSubsystem colorSubsystem = new ColorSubsystem();
    private ColorCommand colorCommand = new ColorCommand(colorSubsystem, Constants.Colors.Blue);

    private Intake intake = new Intake();
    private Shooter shooter = new Shooter();

    private IntakeCommand intakeCommand = new IntakeCommand(intake);
    private ShooterCommand shooterCommand = new ShooterCommand(shooter);

    public RobotContainer() {
        configureButtonBindings();

        drive.setDefaultCommand(driveCommand);        
    }

    private void configureButtonBindings() {
        new JoystickButton(controller, Button.kA.value).whenPressed(colorCommand);
        new JoystickButton(controller, Button.kBumperLeft.value).toggleWhenPressed(intakeCommand);
        new JoystickButton(controller, Button.kBumperRight.value).toggleWhenPressed(shooterCommand);
    }

    public Command getAutonomousCommand() {
        return m_autoCommand;
    }
}
```

```java
import frc.robot.commands.*;
import frc.robot.subsystems.*;
```
Here I changed the import statements to use the `*` character. This is a wildcard saying that I want to import **every class** from that package, which is important since I need to create all of my subsystems in the RobotContainer file. 

```java
    private Intake intake = new Intake();
    private Shooter shooter = new Shooter();

    private IntakeCommand intakeCommand = new IntakeCommand(intake);
    private ShooterCommand shooterCommand = new ShooterCommand(shooter);
```
Here I am initializing the Intake and Shooter, alongside their respective commands. 


```java
        new JoystickButton(controller, Button.kBumperLeft.value).toggleWhenPressed(intakeCommand);
        new JoystickButton(controller, Button.kBumperRight.value).toggleWhenPressed(shooterCommand);
```
Here I am creating new triggers that will correspond to the left and right bumpers on the Xbox controller. When the left bumper is pressed, intake will toggle, when it is the right, the shooter will toggle.

Now you will have the code ready to control a very basic version of the Infinite Recharge robot we used!