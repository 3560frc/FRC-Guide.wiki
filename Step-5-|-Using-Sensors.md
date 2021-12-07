In this step, we will start to use sensors in our code.

# What are sensors?
Sensors are very important devices, they are a way for us to get input from the real world into our robot. To a certain extent, even our Xbox controller can be considered a sensor. It senses input from the user and lets the robot know what to do with it. 

# How can we use sensors in our code?
Sensors can be implemented very easily, some of them have to be installed (like how we installed the libraries for the motors controllers), while others are built into WPILib. The color sensor we will be using is actually not built into WPILib, so we will have to install it.

## Installing Color Sensor Libraries
1. Click the WPILib Button: ![WPILib Button Location](https://i.imgur.com/bnZVPZ7.png)
2. Run the command: `>WPILib: Manage Vendor Libraries`
3. Click the option: `Install new libraries (online)`
4. Add the URL: `http://revrobotics.com/content/sw/color-sensor-v3/sdk/REVColorSensorV3.json`
5. Press Enter and it should be installed! (Allow the build to run

## What is the Color Sensor supposed to do?
Watch the [kickoff video](https://www.youtube.com/watch?v=gmiYWTmFRVE). We will be trying to spin the wheel and position it to a certain color. There will be a wheel and a color sensor working together in an attempt to spin the wheel to the right position.

# Adding it into code
We are going to make a subsystem that will use the color sensor and motor together and spin the wheel to a certain color. This is what we will implement into our code.

## File: Constants.java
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
}
```
Added a new CAN ID for the motor controller that will be used to spin the color wheel. Also added a minimumColorConfidence value, which will be used to ensure that we have the right color in our code. Finally, there is a Colors class to use later in my code. These are the colors on the wheel. The values for these colors have been predetermined, don't worry about them for now. 

## File: ColorSubsystem.java

```java
package frc.robot.subsystems;

import com.ctre.phoenix.motorcontrol.can.WPI_TalonSRX;
import com.revrobotics.ColorMatch;
import com.revrobotics.ColorMatchResult;
import com.revrobotics.ColorSensorV3;

import edu.wpi.first.wpilibj.I2C;
import edu.wpi.first.wpilibj.util.Color;
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Constants;

public class ColorSubsystem extends SubsystemBase {
    private I2C.Port port = I2C.Port.kOnboard;
    private ColorSensorV3 colorSensor;
    private ColorMatch colorMatcher;

    private WPI_TalonSRX spinMotor;

    public ColorSubsystem() {
        colorSensor = new ColorSensorV3(port);
        colorMatcher = new ColorMatch();

        // Add the Colors
        colorMatcher.addColorMatch(Constants.Colors.Blue);
        colorMatcher.addColorMatch(Constants.Colors.Green);
        colorMatcher.addColorMatch(Constants.Colors.Red);
        colorMatcher.addColorMatch(Constants.Colors.Yellow);

        // Add the Motor
        spinMotor = new WPI_TalonSRX(Constants.spinID);
    }

    public Color getColor() {
        return colorSensor.getColor();
    }

    public ColorMatchResult getClosestMatch(Color color) {
        return colorMatcher.matchClosestColor(color);
    }

    public void spin(double speed) {
        spinMotor.set(speed);
        spinMotor.feed();
    }

    public void stop() {
        spinMotor.stopMotor();
    }
}
```

```java
    private I2C.Port port = I2C.Port.kOnboard;
    private ColorSensorV3 colorSensor;
    private ColorMatch colorMatcher;

    private WPI_TalonSRX spinMotor;
```
These are the different components we will need to create our subsystem. There is the port that the sensor is connected to, alongside the Sensor itself. We will also be creating the ColorMatcher, this will be used to match the colors easily. Finally, we will be needing a motor controller that will control the spin motor.

```java
    public ColorSubsystem() {
        colorSensor = new ColorSensorV3(port);
        colorMatcher = new ColorMatch();

        // Add the Colors
        colorMatcher.addColorMatch(Constants.Colors.Blue);
        colorMatcher.addColorMatch(Constants.Colors.Green);
        colorMatcher.addColorMatch(Constants.Colors.Red);
        colorMatcher.addColorMatch(Constants.Colors.Yellow);

        // Add the Motor
        spinMotor = new WPI_TalonSRX(Constants.spinID);
    }
```
In the constructor, we will create the objects mentioned above. I am also adding in the colors from the `Constants.java` file to our color matcher. The matcher will consider these options while finding the closest color.

```java
    public Color getColor() {
        return colorSensor.getColor();
    }
```
This function is to get the color seen by our color sensor.

```java
    public ColorMatchResult getClosestMatch(Color color) {
        return colorMatcher.matchClosestColor(color);
    }
```
This function is to get the closest match to the color inputted into our color matcher.

```java
    public void spin(double speed) {
        spinMotor.set(speed);
        spinMotor.feed();
    }

    public void stop() {
        spinMotor.stopMotor();
    }
```
These functions are to control the spin motor itself.

## File: ColorCommand.java
```java
package frc.robot.commands;

import com.revrobotics.ColorMatchResult;

import edu.wpi.first.wpilibj.util.Color;
import edu.wpi.first.wpilibj2.command.CommandBase;
import frc.robot.Constants;
import frc.robot.subsystems.ColorSubsystem;

public class ColorCommand extends CommandBase {
    private ColorSubsystem colorSubsystem;
    private Color goalColor, currentColor;

    public ColorCommand(ColorSubsystem subsystem, Color goal) {
        colorSubsystem = subsystem;
        goalColor = goal;
        addRequirements(subsystem);
    }

    @Override
    public void initialize() {
        // Spin "slowly" allowing for the color sensor to read.
        colorSubsystem.spin(0.1);
    }

    @Override
    public void execute() {
        // Keep Updating the Color
        currentColor = colorSubsystem.getColor();
    }

    @Override
    public void end(boolean interrupted) {
        // Stop spinning the system
        colorSubsystem.stop();
    }

    @Override
    public boolean isFinished() {
        ColorMatchResult result = colorSubsystem.getClosestMatch(currentColor);
        if (result.color == goalColor && result.confidence >= Constants.minimumColorConfidence)
            return true;
        else
            return false;
    }
}
```

```java
    private ColorSubsystem colorSubsystem;
    private Color goalColor, currentColor;

    public ColorCommand(ColorSubsystem subsystem, Color goal) {
        colorSubsystem = subsystem;
        goalColor = goal;
        addRequirements(subsystem);
    }
```
The constructor will set the addresses of our different elements. One of them being the goal color, the other being the ColorSubsystem itself. I am also creating an object, currentColor, that will store the currentColor seen while our command executes.

```java
    @Override
    public void initialize() {
        // Spin "slowly" allowing for the color sensor to read.
        colorSubsystem.spin(0.1);
    }

    @Override
    public void execute() {
        // Keep Updating the Color
        currentColor = colorSubsystem.getColor();
    }

    @Override
    public void end(boolean interrupted) {
        // Stop spinning the system
        colorSubsystem.stop();
    }
```
When initially adding the command to the scheduler, we will turn on the spin motor to slowly spin the wheel, allowing us to actually get a variance on what color we are seeing.

On the execute block, we are continuosly updating the currentColor with the current color seen by our color sensor.

When the command ends, we will stop the spin motor (setting it to the right position).

```java
    @Override
    public boolean isFinished() {
        ColorMatchResult result = colorSubsystem.getClosestMatch(currentColor);
        if (result.color == goalColor && result.confidence >= Constants.minimumColorConfidence)
            return true;
        else
            return false;
    }
```
We know our command should end when the correct color has been seen by the color sensor. So, we will get the closest match every time we update the current color. We will then compare the color to see if it's the same as our goal color. We will also see if the confidence of the sensor (also a percent between 0 and 1) meets our minimum threshold. Sometimes we might see the color brown, and since we only have 4 options for our color sensor, we want to make sure the sensor verifies the fact that it is really the color we need.

## File: RobotContainer.java
```java
package frc.robot;

import frc.robot.commands.ColorCommand;
import frc.robot.commands.DriveCommand;
import frc.robot.commands.ExampleCommand;
import frc.robot.subsystems.ColorSubsystem;
import frc.robot.subsystems.DriveSubsystem;
import frc.robot.subsystems.ExampleSubsystem;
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

    public RobotContainer() {
        configureButtonBindings();

        drive.setDefaultCommand(driveCommand);        
    }

    private void configureButtonBindings() {
        new JoystickButton(controller, Button.kA.value).whenPressed(colorCommand);
    }

    public Command getAutonomousCommand() {
        return m_autoCommand;
    }
}
```

```java
    private ColorSubsystem colorSubsystem = new ColorSubsystem();
    private ColorCommand colorCommand = new ColorCommand(colorSubsystem, Constants.Colors.Blue);
```
Initialize the color subsystem and the color command with the target color being `Blue`.

```java
    private void configureButtonBindings() {
        new JoystickButton(controller, Button.kA.value).whenPressed(colorCommand);
    }
```
Attach the color command to a joystick button. To set what button it is, we are saying it's `kA`, which is essentially the A button on our controller. This means that when the `A` button is pressed, the colorCommand will activate.

Congratulations you have added a color spinner system to your robot!