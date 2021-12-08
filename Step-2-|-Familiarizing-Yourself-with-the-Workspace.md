This next step will provide information on the VSCode Project directory, alongside adding some information to make the project more readable!

# Robot Anatomy
The robot itself can be broken up into different "organs" that perform different actions. The one that the programming team will be most invested in will be the RoboRIO. The RIO is essentially a mini-computer that will run the code that we write, controlling the robot. The RIO can connect to sensors and controllers using different means, and will connect to our computer through WiFi!

# Project Structure

Use the numbers from the diagram, and match them to the descriptions I provide

```
<Project Name>
├── .gradle
│  └ ... (Irrelevant)
├── .vscode
│  └ ... (Irrelevant)
├── .wpilib
│  └ ... (Irrelevant)
├── build
│  └ ... (Irrelevant)
├── gradle
│  └ ... (Irrelevant)
├── src
│   ├─ main
│      ├─ deploy (1)
│      └─ java / frc / robot (Multiple folders concatenated into one) (2)
│         ├─ commands (3)
│         ├─ subsystems (4)
│         Constants.java (5)
│         Main.java (Irrelevant, for now)
│         Robot.java (Irrelevant, for now)
│         RobotContainer.java (6)
├── vendordeps (7)
│   ... (Irrelevant, for now)
```

1. This folder is where you can put any file that you want to be uploaded to the RoboRIO for any purpose (ex. reading them in your code)
2. This folder will contain all of your code, it is the one you will be spending the majority of your time in.
3. This folder will house [Commands](#commands)
4. This folder will house [Subsystems](#subsystems)
5. Constants are simply a value/variable that we may use in many different places in our code. For example, you might store all the pins to different motors, sensors, etc in this file. This is because the pins may change multiple times as the robot design changes, and having all the pins in 1 file makes it easier to change than having to look through many different files.
6. This is where we define the behavior of our robot, including how different buttons will interact with the robot.
7. This folder will be where we store all the libraries used in our code. This will be explained in later steps.

## Subsystems

A robot typically has many motors, sensors, and other components. To help organize these components, we split them into `Subsystems` based on their function.

An example of a subsystem is a `Drive Subsystem` which might contain the drive train responsible for driving the actual robot.

We might also have a `Claw Subsystem` which might contain a claw hand and other components used to grab items.

Each subsystem will provide ways to interact with them from the outside. For example, the `Drive Subsystem` might have a `tankDrive(double leftSpeed, double rightSpeed)` function which will set the individual right and left drive motors to the speeds provided or a `stop()` function, which will stop the drivetrain completely. 

Anyone using these two functions **do not** need to know exactly the type of motors being used, how they work, what pins they are connected to, etc. That is the beauty of subsystems, as they **hide these unnecessary details behind a simple function.**

## Commands

Commands are the behaviors of the robot. They use the robot's `Subsystems` to perform different actions.

For example, let's suppose you wanted to create a `Spin Command` which would turn the robot 180 degrees:

This command might interact with a `Drive Subsystem` that you created for the robot as it requires using motors to move the robot.

------------

Now, let's suppose you wanted to create a `Automatic Shoot Command` which would drive the robot to the shooting area and shoot a ball:

This command might interact with a `Drive Subsystem` to drive the robot to the shooting area, then a `Shooter Subsystem` to shoot the ball.

**As you can see, the `Drive Subsystem` is being used by multiple commands**. This is another reason why we create subsystems, since they allow the *same drive code* to be shared between *multiple parts* of our robot, instead of having to duplicate the same code in multiple places, which can lead to a big mess.

# Adding git to your project
This section is assuming you have git set up and downloaded. Please visit Step 1 if you are not yet at this step.

Open a terminal by pressing (CTRL + SHIFT + `) or clicking it from the top bar.

Run these commands one by one to create a new git project:

Create A New Git Repository/Project:
```sh
git init
```
Add all your files in your folder to the git project. This will let git track
any changes you make to your files:
```sh
git add .
```
A commit is a version of your code, like a save point.
You can create your first commit/save point here with a message:
```sh
git commit -m "Initial Files and Project Structure"
```

Now you can update your git repository by running `git add .` to add any new files/changes you make to the project, and `git commit -m "message"` to create a new commit/save point. **Make sure you run the git add command before committing, you need to add your changes before you list them down!** Adding a remote, alongside more complicated git commands will be covered in the later steps.

Now you can proceed to add your first new file, a README! READMEs are used to provide others with some information on your topic. To create a file, use the `+` button with a page behind it (red), folders are made using the `+` button with a folder behind it (blue):

![File Creation Location](https://i.imgur.com/aLD08ep.png)

Create a file called `README.md` and then add this content on the inside

```md
# <Project Name>

<Description of your project>
```

Commit these changes to your git repository, and we are ready to move on to the next step! 