Continuous Rotation (CR) servos are incredibly useful when you need motor-like movement but don't have the room for a full motor. Sadly, they are often misaligned and require the programmers to find the specific values at which they are at rest and at full speed. This was something we didn't realize for much of the season, and we found our CR servos moving continuously during matches instead of sitting still as expected.

#### How Servos and CR Servos work
Servos are a small motor, that through a potentiometer, has it's range limited. The potentiometer turns as the motor does; thus, once the motor reaches the min or max distance, the potientiometer

#### Correcting Misaligned CR Servos
Some CR servos, when they recieve the value that normally would result in them stopping, instead continue to turn. For example, using the code `crservo.setPower(0)` will not result in the motor stopping. Instead, something like `crservo.setPower(-.01)` or `crservo.setPower(.01)` will. This is one way to make the CR Servo stop. 
Another method is to declare a CR Servo as a regular servo, as in `private Servo crservo`. Hardware wise, there is a CR Servo, but you use the servo methods in the code. Since a CR Servo is just a Servo that always thinks it's the center, the servo methods can be used to control it as well. `crservo.setPosition(.5)` would stop it, in theory. However, this may not be correct. To correct this, a value near .5 may have to be used. One of our CR Servos had `crservo.setPosition(.48)` as the code to seize movement. To make it move, use a position skewed to one side of the center value. The farther away the position is to the center value, the faster the movement of the CR Servo. The easiest way to find this value is to create a TeleOp with two buttons to raise and lower a variable, then set the CR Servo's position to that variable. An implementation of this can be found at the end

***
    package org.firstinspires.ftc.teamcode;

    import com.qualcomm.robotcore.eventloop.opmode.OpMode;
    import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
    import com.qualcomm.robotcore.hardware.Servo;
    import com.qualcomm.robotcore.util.ElapsedTime;

    @TeleOp(name="Telebop_ServoAlign", group="MAIN")
    //@Disabled
    public class Teleop_ServoAlign extends OpMode {
    private ElapsedTime runtime = new ElapsedTime();

    //The CR Servo. Replace crservo with the name of your crservo in your robot config

    private Servo crservo = null;

    //Used to add a cooldown to the button, so it won't trigger so quickly
    //Thus you can actually finely control the values
    private long pressTracker = 0;

    //The position the Cr servo will be set to
    private double position = .5;
    @Override
    public void init() {
        telemetry.addData("Status", "Initialized");

    }


    @Override
    public void init_loop() {}

    @Override
    public void start() {
        runtime.reset();
    }

    @Override
    public void loop() {
        //We check if the time since the last button press is greater than 500 ms, and that the button is down
        if (gamepad1.dpad_down && System.currentTimeMillis() - pressTracker > 500) {
            //Reset last button press time
            pressTracker = System.currentTimeMillis();

            //Decrement position, since dpad_down
            position = position - .01;
        } else if (gamepad1.dpad_up && System.currentTimeMillis() - pressTracker > 500) {
            //Reset last button press time
            pressTracker = System.currentTimeMillis();

            //Increment position, since dpad_up
            position = position + .01;
        }

        crservo.setPosition(position);

        telemetry.addData("Status", "Running: " + runtime.toString());
        //The current value of position to telemetry
        telemetry.addData("Current Position", position);
        telemetry.update();
    }

    @Override
    public void stop() {}
        }