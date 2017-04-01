Best information on subject so far:

Wherever you have your CBP file installed you will have to add 2 things. 

* The first thing is really easy..navigate to the CBP folder and select brewapp/base/automatic/init.py. 

Within that init.py file you will just have to add 1 line at the bottom "import pwmstep" save the file. 
* next you are going to have to make a new file at brewapp/base/automatic/pwmstep.py. 

* Navigate to the brewapp/base/automatic and right click and say "new file". 
Name that file "pwmstep.py". 

* Now go to https://github.com/.../brewapp/base/automatic/pwmstep.py copy that whole code(57lines) and just paste it into the new file you just made. 

* Save it. 

Reboot your system and it should be all set.