## Writing an opmode
As we've learned to program FTC robots, we've really only created opmodes one way—by extending the LinearOpMode class. However, there's actually another more basic class we could use instead. Here's an explanation of how the two relate to each other.
### OpMode
The most basic way to implement an opmode. When you extend it with your own class, you need to implement:
- `init()`: is called once after the init button is pressed
- `init_loop()` _(optional)_: is called repeatedly until the opmode is started or stopped
- `start()` _(optional)_: is called one time after the start button is pressed
- `loop()`: is called repeatedly until the opmode is stopped
- `stop()` _(optional)_: is called once after the opmode has been stopped

### LinearOpMode
This class, which we've used most often, itself extends OpMode and simplifies the process of writing code.
- `runOpMode()`: all code to run during the opmode is contained in this single function.

In order to separate out what should happen after the init button and start buttons are pressed, respectively, LinearOpMode gives you a number of helper functions:
- `waitForStart()`: constantly loops until the start button has been pressed, at which point your opmode will continue executing its code
- `sleep()`: pauses execution of additional code. Very useful when actions take time and you don't want anything else to take place in the mean time.
- `opModeIsActive()`: returns a true value after the start button has been pressed and before the stop button has been pressed or the opmode has died due to an error. This value can be used to break out of lops inside your runOpMode method. The value will be false both before the start button has been pressed as well as after the stop button has been pressed or there's been a significant error.
- `opModeInInit()`: returns true when the opmode has not yet been started but it has been inited and has not been requested to stop.
- `isStarted()`: has the start button (i.e. "play") been pressed?
- `isStopRequested()`: should we be stopping (e.g. the stop button has been pressed).


## What does a competitive auton do or need to know?
- which of the game tasks are we going to try and achieve
- which alliance are we a part of
-where are we starting

## In planning possible autons, what needs to be taken into account?
- Does alliance color alter anything about field geometry or where we need to go to accomplish tasks?
- In which directions is the field symmetrical? Linearly side-to-side? Front-to-back? Diagonally or rotationally symmetrical?
- Where on the field are robots allowed to start?
- How many different types of tasks are there to complete in auton?
- What is our alliance partner likely to want to do, and how can we accommodate that?
- What is the minimum amount of information we need to provide in opmode names so that the drive team knows which to choose

## Why do we have so many base class options for auton?
It’s just like we’ve been talking all along: part of programming is building a higher-order vocabulary that is closer to human goals.

Part of that is about reducing unneeded complexity in the code we write. If we determine there’s a good clear way to do something, or questions that we don’t need to ask every time, abstract those away.


### BuzzBotAutonomousOpMode