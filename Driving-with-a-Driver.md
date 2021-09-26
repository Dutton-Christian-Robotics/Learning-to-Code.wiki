So far we've only looked at autonomous opmodes where we determine in advance what the robot should do. But that's only a portion of an FtC game. How do we make the robot do what our driver and manipulator want it to?

Opmode objects come with two property variables, gamepad1 and gamepad2, each of which gives the ability to determine what buttons or sticks are pressed on the controller.

* properly interpreting values for each
* responding to differential power
* need a new robot that can adjust its power

## Available Controls
Types: analog and digital
* left_stick_y, left_stick_x, right_stick_y, right_stick_x
* quirks of the y axis
* left_trigger, right_trigger
* left_bumper, right_bumper
* dpad_up, dpad_down, dpad_left, dpad_right
* x, y, a, b

## Other Controls
* left_stick_button, right_stick_button
* back, guide, start