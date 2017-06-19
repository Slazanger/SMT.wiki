Contained within the data is a file called JumpBridges.txt which contains a list of the jump bridges, both friendly and hostile.

The jump bridges are in the format :

System Location <-> System Location

Eg a jump bridge from C2X-M5 Planet 1 Moon 1 to TVN-FM Planet 2 moon 3 will be in the format 

`C2X-M5 1-1 <-> TVN-FM 2-3`

Which will be drawn on the map as 

![Jump Bridge](http://i.imgur.com/AL4cc0C.png)

All entries up until the marker in the file  `---HOSTILE---` will be tagged as friendly, all following will be hostile. Also all lines starting with a # will be ignored. For example

so for example

`        # friendly go here`
        `C2X-M5 1-1 <-> TVN-FM 1-1`
        `---HOSTILE---`
        `# Delve - Goons`
        `T8T-RA 2-1 <-> 9CG6-H 10-3`
        `A-BO4V 4-1 <-> QX-LIJ 3-1`
        `KEJY-U 6-2 <-> 4-2UXV 5-1`
        `F2OY-X 4-6 <-> T5ZI-S 6-1`
        `8-YNBE 6-1 <-> SVM-3K 6-10`
        `E-VKJV 2-1 <-> 7-K6UE 9-1`
        `BX-VEX 5-1 <-> 8WA-Z6 3-1`
        `4K-TRB 3-1 <-> QC-YX6 3-1`
        `E3OI-U 3-3 <-> D-3GIQ 4-1`
        `R5-MM8 5-1 <-> GY6A-L 3-1`
        `T-J6HT 3-1 <-> 4X0-8B 10-4`
        `D-W7F0 5-9 <-> 1-SMEB 10-2`
        `JP4-AA 2-1 <-> Q-02UL 1-1`
        `FM-JK5 5-1 <-> ZA9-PY 7-1`
        `23G-XC 4-1 <-> MJXW-P 7-3`
        `PUIG-F 6-3 <-> 3-DMQT 6-1`
        `J-LPX7 7-3 <-> N-8YET 10-1`
        `1DQ1-A 5-1 <-> 39P-1J 6-1`
        `5BTK-M 7-1 <-> 8RQJ-2 2-1`
        `Y-OMTZ 7-1 <-> S-6HHN 8-8`
        `MO-GZ5 7-2 <-> 7UTB-F 1-1`
        `7G-QIG 3-1 <-> 31X-RE 6-12`

Will result in Delve looking like this 
![hostile delve](http://i.imgur.com/OD1yvh7.png)


