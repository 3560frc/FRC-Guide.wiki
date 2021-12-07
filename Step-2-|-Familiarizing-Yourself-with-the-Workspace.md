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

1. This folder is where you can put files that you want to be uploaded to the RoboRIO for any purpose (reading them in your code)
2. This folder will contain all of your code, it is the one you will be spending the majority of your time in.
3. This folder will house [Commands](#commands)
4. This folder will house [Subsystems](#subsystems)
5. This file is where you can specify constants in your code. Constants are used to store values that might be changed often, but they are used in many places in your code. This is so that these values are easy to change, and don't have to be changed in multiple places in your code.
6. This is where we define the behavior of our robot, including how different buttons will interact with the robot.
7. This folder will be where we can add extensions to our code, that will become relevant in later steps.

## Subsystems

Subsystems are different "parts" of a robot. It can be considered splitting up the robot into sections that have different functions. For example, a subsystem could be the drive train as that is the part of the robot that "drives" the robot. Another subsystem could be a claw hand that is used to "grab" stuff. Each subsystem has different components (sensors, motors, etc...), and each subsystem has some purpose for the robot.

## Commands

Commands are behaviors of a robot. Just as the subsystem is a part of the robot that has some purpose, commands take these subsystems to perform an action. For example, a Spin Command might spin the robot 360 degrees. It would require the use of the drive subsystem. However, a spin and shoot command would require the use of the drive subsystem and some shooter subsystem.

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