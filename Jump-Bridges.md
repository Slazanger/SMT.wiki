Contained within the data is a file called JumpBridges.txt which contains a list of the jump bridges, both friendly and hostile.

The jump bridges are in the format :

System Location <-> System Location

Eg a jump bridge from C2X-M5 Planet 1 Moon 1 to TVN-FM Planet 2 moon 3 will be in the format 

`C2X-M5 1-1 <-> TVN-FM 2-3`

Which will be drawn on the map as 

![Jump Bridge](http://i.imgur.com/AL4cc0C.png)

All entries up until the marker in the file  `---HOSTILE---` will be tagged as friendly, all following will be hostile. Also all lines starting with a # will be ignored. For example

so for example

`        # friendly go here

        C2X-M5 1-1 <-> TVN-FM 1-1

        ---HOSTILE---

        # Delve - Goons

        T8T-RA 2-1 <-> 9CG6-H 10-3

        A-BO4V 4-1 <-> QX-LIJ 3-1

        ....`


Will result in Delve looking like this 
![hostile delve](http://i.imgur.com/OD1yvh7.png)


Both the hostile and friendly jump bridges can be toggled on/off in the map controls