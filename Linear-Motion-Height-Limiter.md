In our linear motion design, if you raise it up too high, the whole thing will break. This prompted us to create a limiter for the maximum height you can raise it up in the code. The first thing we had to do was find what the max value of the linear motion was. We did this by adding the following telemetry to our robot: 

`telemetry.addData("left Cap", robot.getCurPosLCap());
 telemetry.addData("right Cap", robot.getCurPosRCap());`

Where the called functions return the current position of the linear motion motors. We then ran the motors until the string was maxed out. At this point we took the greater of the two values and made it the maximum. We then implemented a function in the bot class which returned whether we are maxed out or not. Here is the code: 

   `public boolean getIsCapMaxed()  
    {  
        if (leftCap.getCurrentPosition() > maxCapTicks && rightCap.getCurrentPosition() > maxCapTicks)  
        {  
            return false;  
        }  
       return true;  
    }`

We then implemented this into the call for lifting the linear motion in the teleop program. 

`if (gamepad2.dpad_up && !robot.getIsCapMaxed())
            {
                robot.liftCap();
            }
            else if (gamepad2.dpad_down)
            {
                robot.lowerCap();
            }
            else
            {
                robot.stopLiftCap();
            }`

This allows our drivers to not have to worry about over extending in endgame and only worry about actually capping.