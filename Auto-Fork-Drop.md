This year, our linear motion had two forks which are dropped by a short raise and lower of the motion. In order to perfect this and remove driver error, the programmers implemented an automatic fork drop. Here is the code: 

if (gamepad2.dpad_right)
        {
            capRoutine = true;
            timer.reset();
        }

        if (capRoutine)
        {
            if (timer.milliseconds() < 1500 && timer.milliseconds() > 500 && !robot.getIsCapMaxed())
            {
                robot.liftCap();
            }
            else if (1750 < timer.milliseconds() && timer.milliseconds() < 2500)
            {
                robot.lowerCap();
            }
            else if (timer.milliseconds() > 2750)
            {
                capRoutine = false;
            }
            else
            {
                robot.stopLiftCap();
            }
        }