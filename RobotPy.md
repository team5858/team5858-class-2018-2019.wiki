# Robot Code Architecture

Here are several python robot examples:

https://github.com/robotpy/examples

## IterativeRobot Baseclass

Examples built on this are simple and concise. You provide overrides for autonomous/teleop init/periodic.

  - robotInit
  - teleopInit
  - teleopPeriodic

## CommandBasedRobot Baseclass

This baseclass overrides the "periodic" functions with the command scheduler.

### oi.py
This assigns commands to button actions. The `robot.py` module calls this and then caches a reference to the sticks for others to use.

### robot.py
This is the main module. Use `robotInit` to initialize subsystems and such. Use `robotInit` to get the operator controls and reference them in the robot.

Use `autonomousInit` and `teleopInit` to start commands for different modes.

### subsystems


