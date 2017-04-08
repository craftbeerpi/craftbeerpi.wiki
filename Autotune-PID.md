You can autotune your system following these steps:

- First set the folder permission of `/home/pi/craftbeerpi` to 777 (chmod) (this is to allow a file to be written later)
- Select pid_autotune logic as automatic logic for your kettle (in kettle setup)
- Set a temperature setpoint. Usually something between 50C to 60C works well.
- Add the amount of water you usually use
- Turn on pump if you use it
- Enable automatic control (the Car symbol)
- Wait until the autotune logic disables automatic control itself.

This can take up to an hour or more (depending on the individual hardware setup and the setpoint temperature), because the autotune logic tries to oscillate around the setpoint. 

The problem is, that after overshooting the setpoint, it has to wait until the temperature drops below the setpoint which usually takes some time.

The results will be saved to a file named pidparams.txt in the craftbeerpi working directory (usually: `craftbeerpi/pidparams.txt`)

Use different sets of PID values depending on how many liters you are regulating on, and the sensor/kettele setup.

so if you use sometimes 20 Liters, and sometimes 50 liters then just use/enter two different sets of PID vlaue sets created by using pid_autotune once before.

These values can be entered into PIDcontol at a later time. 

Example of `pidparams.txt` file:
```
rule: pessen-integral
P: 151.576136278
I: 370.027089586
D: 23.3424538421

rule: ziegler-nichols
P: 124.827406347
I: 243.782553139
D: 15.9792827405

rule: brewing
P: 1697.65272631
I: 248.658204202
D: 9.65858867868

rule: some-overshoot
P: 70.7355302631
I: 138.143446779
D: 24.1464716967

rule: ciancone-marlin
P: 64.3050275119
I: 276.286893558
D: 8.1301251504

rule: tyreus-luyben
P: 96.4575412678
I: 42.3849211708
D: 15.6795270758

rule: no-overshoot
P: 42.4413181578
I: 82.8860680674
D: 14.487883018
```

:bulb: Hint: If you aren't sure how auto tuning works, you can do a dry run on this [**brewing kettle simulation**](https://github.com/hirschmann/pid-autotune).
