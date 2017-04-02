Best information on subject so far:

The Pulse With Modulation (regulate % power on heater), it can be manually added to CBP2.2
and is expected to be part of CBP version 3.0

Because this regulation involves constant on/off cycles, it is not suitable for mechanical relays.
However Sold State Relays is fine for this purpose.

Wherever you have your CBP file installed you will have to add 2 things. 

* The first thing is really easy..navigate to the CBP folder and select brewapp/base/automatic/__init__.py 

Within that __init__.py file you will just have to add 1 line at the bottom "import pwmstep" save the file. 
* next you are going to have to make a new file at brewapp/base/automatic/pwmstep.py. 

* Navigate to the brewapp/base/automatic and right click and say "new file". 
Name that file "pwmstep.py". 

* Now go to https://github.com/.../brewapp/base/automatic/pwmstep.py copy that whole code(57lines) and just paste it into the new file you just made. ([link](https://github.com/Ph03n1X1/craftbeerpi/blob/45bc3ae2e056637aba8dfb7c911fb26b4b325fb1/brewapp/base/automatic/pwmstep.py))

* Save it. 

Reboot your system and it should be all set.