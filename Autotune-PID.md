You can autotune your system following these steps:

* Select pid_autotune logic as automatic logic for your kettle (in kettle setup)
Set a temperature setpoint. Usually something between 50C to 60C works well.

* Enable automatic control 
* Wait until the autotune logic disables automatic control itself.

This can take up to an hour or more (depending on the individual hardware setup and the setpoint temperature), because the autotune logic tries to oscillate around the setpoint. 

The problem is, that after overshooting the setpoint, it has to wait until the temperature drops below the setpoint which usually takes some time.

The results will be saved to a file named pidparams.txt in the craftbeerpi working directory (usually: `craftbeerpi/pidparams.txt`)

Use different sets of PID values depending on how many liters you are regulating on, and the sensor/kettele setup.

so if you use sometimes 20 Liters, and sometimes 50 liters then just use/enter two different sets of PID vlaue sets created by using pid_autotune once before.