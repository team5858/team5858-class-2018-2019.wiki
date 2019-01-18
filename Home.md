# Build Season

## January 18, 2019

We didn't push the code changes we made to the repo (yet). When we do, here is some documentation for the drivetrain
subsystem:

We use the CAN bus motor controllers from CTRE:

## Talon SRX

https://www.vexrobotics.com/217-8080.html

https://www.vexrobotics.com/217-8080.html#Docs_&_Downloads

## Victor SPX

https://www.vexrobotics.com/217-9191.html

https://www.vexrobotics.com/217-9191.html#Docs_&_Downloads

## January 17, 2019

We worked a tiny bit on fixing some buzzer/lights for another teacher.

We got the CTRE motor libraries imported into our code. The hardest part was finding the correct names of things. Hopefully
Saturday we'll get some motors turning.

## January 15, 2019
## January 14, 2019

## January 12, 2019 (Saturday)

### Code Team
Over the day today Garland, Allison, and Thomas wired up three demo boards on plywood. Each board has two different kinds of CTR CAN bus motor controllers (four total each board).

Erin, Cedric, Jayden, and Topher worked to upload the latest firmware to the boards.

We discovered that the CAN module is no longer part of the RoboRIO web dashboard. Instead you have to install the CTRE Toolsuite: https://www.ctr-electronics.com/downloads/pdf/CTRE%20Toolsuite%20Installation%20Guide.pdf

This allows you to update the RoboRIO and any CTRx devices on the bus (including the PDP).

We hooked a red LED to DIO-0 and a greed LED to DIO-2. We hooked a switch (with pull-down resistor) to DIO-1.

We used the tinker code in our repo: https://github.com/team5858/team5858-class-2018-2019/blob/master/tinker/robot.py

We were able to turn the lights on and off by switching between autonomous and teleop mode. We didn't get as far as mapping the LEDs to the controller. That is the next logical step.

You run the `robot.py` code to push it to the robot. Be sure you are connected to the router (either physical or wifi) and issue this command:

```
py robot.py deploy
```

This worked fine on my personal laptop. We were unable to get this to run on the official coding laptops. The process starts as it does on my computer, but it hangs before finally uploading the code. We were figuring out why when the day ended.

Recap:
  - All RoboRIOs and Wifi Radios updated to the latest firmware
  - Installed the CTRE tools to update the PDPs and motor controllers if required
  - Built three demo boards with three working RoboRIO systems

TODO:
  - Figure out how to run all three boards at the same time (they try and broadcast the same wireless SSID).
  - Figure out why the upload doesn't work from the official laptops but does from mine
  - Continue the "hello world" process by mapping the LEDs to buttons on the controller

## January 10, 2019

### Code Team

We continued to update the RoboRIO and radios to 2019.

## January 8, 2019

## January 7, 2019

Chris got the team discussing strategy and goals.
