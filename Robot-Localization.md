## Overview
- Localization is all about knowing where you robot is. There are several ways we could think of this:
   - Robot-Centric: coordinates that are relative to where the robot was at a particular point in time, such as the start of the opmode.
   - Field-Centric: a set of stable coordinates that don't change based on where a robot started and instead are based on the robot's position on the field. For FTC, the "origin" (the point where x=0 and y=0) is the center of the field.

## Things to Remember
- The origin in the FTC field coordinate system is the center of the field. Note that it appears FRC does **not** follow this.
- FTC field coordinates have the side-to-side axis (perpendicular to the alliance walls) as the Y axis. At least for me, this is counter intuitive. Positive numbers head from the origin to the blue alliance side.
- The X axis runs perpendicular to the "audience" wall and the upstage wall. Values increase positively towards the audience.