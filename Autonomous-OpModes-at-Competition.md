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

## Is "simple" enough?
The basic structure that OpMode and LinearOpMode give us is all we need if we're learning to program or we're writing a simple opmode to run as a utility (e.g. "let's test that motor" or "can we sense AprilTags?"). We are given:
- A recipe for where to put our code (i.e. `runOpMode`)
- Access to the robot's hardware through `hardwareMap`
- A way to communicate information back to the driver through `telemetry`

In a competition setting, there's additional information that we need to keep track of. Some of this is information the drive team needs to know to select the right opmode. Some of it is information that will actually make it into our code.
- How many different types of tasks are there to complete in auton? Which of them are we trying to achieve?
- Which alliance are we a part of? Does alliance color alter anything about field geometry or where we need to go to accomplish tasks?
- In which directions is the field symmetrical? Linearly side-to-side? Front-to-back? Diagonally or rotationally symmetrical?
- Where on the field are robots allowed to start? Where is the best place to start for what we want to accomplish?
- What is our alliance partner likely to want to do, and how can we accommodate that? Are there certain starting positions on the field that may be more desirable (e.g. teams with less programming experience will have an easier time starting in certain places, or teams with more experience will want to start in certain places that maximize scoring)?
- Are there things we need to wait on for before we can act (e.g. hive tipping in BIOBUZZ)?

## Applying DRY and SOC to competition opmodes
Depending on the game and how much we're trying to accomplish, it's not unusual to have half-a-dozen to a dozen different autonomous opmodes. Once we have even a few opmodes that do many of the same things and only vary in small details, there's a lot of opportunity for using good programming design principles.
- **Don't Repeat Yourself**: there are some things that all our opmodes will do. Each will have the exact same robot variable instantiated from the same robot class. In every match we'll either be on the Red or Blue alliance. And the code it takes to accomplish certain tasks will be the same from opmode to opmode (e.g. there may be one good shooting position that we'll need to return to over and over).
- **Separation of Concerns**: the most well-written autonomous opmode is the one where a programmer can focus only on the specific tasks that the opmode is trying to accomplish. Any other tasks that might need to or should happen along the way (e.g. do we want the robot's LEDs to blink the color of the alliance?) should be taken care of somewhere else.

Throughout the time that we've been learning to program, we've been talking about how part of programming is putting together a higher-order vocabulary that reads **more** like a statement of what we, as humans, want to happen and **less** like a list of specific mechanical actions. One of the reasons we do this is that it reduces unneeded complexity in the code we write. If we determine there’s a good clear way to do something, or questions that we don’t need to ask every time, let's write them perfectly once and then abstract those away. For example:
- It's better to say "drive forward" than it is to say "turn the back left motor on rotating counter clockwise, the front left motor rotating counter clockwise, the front right rotating clockwise, and the back left rotating clockwise."
- It's better for to say "shoot our preloaded pollen, pick-up more from the garden, shoot those, and then park" than it is to list out all the specific commands that make up those actions.

## Base opmodes to extend when writing competition autons

### BuzzBotAutonomousOpMode
This class extends from LinearOpMode and fills in a lot of the details that are relevant to us in BIOBUZZ.
- It defines and instantiates the `BuzzBot bot` variable.
- It uses the vision system to identify what color our alliance is (note that this may not be possible in every season based on field layout and starting position).
- It uses the alliance information to set the LED colors—both after init and while the opmode is running.
- It takes care of any system changes that need to happen before moving into teleop (e.g. making sure the gate is in the blocking position)

To use BuzzBotAutonomousOpMode as your base class, the only functions/methods you need to provide are:
- `setup()` _(optional)_: put here any things you need to do before the rest of the opmode runs. This code executes even before the vision system senses the alliance color.
- `performAutonomous()`: whether it's just a linear set of commands or a loop, this is now the location for the code you write. This itself is only called once, so you'll need to manage any loops on your own.

### BuzzBotStateMachineAutonomousOpMode
A state-machine based opmode functions a little differently. There's no need to manually create a loop. The state machine itself handles stepping through each state, and each state itself handles when it's done or not. The only thing that needs to be done is to set the states that the state machine will work through. To do so, you only need to override:
- `setup()`


## In planning possible autons, what needs to be taken into account?
- What is the minimum amount of information we need to provide in opmode names so that the drive team knows which to choose