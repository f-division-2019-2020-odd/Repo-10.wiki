## ASSIGN WEIGHTAGE FOR THE STATED OBJECTIVES
|OBJECTIVE|WEIGHTAGE|
|--|--|
|SAFETY|9|
|CRUSH BOTH KIND OF CUPS IN LESS TIME|6|
|PORTABLE|5|
|WORK CONTINUOUSLY|4|

# PUGH CHART
|OBJECTIVE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4|
|--|--|--|--|--|
|SAFETY|+|*|+|++|
|CRUSH BOTH KIND OF CUPS IN LESS TIME|+|*|-|+|
|PORTABLE|+|*|+|-|
|WORK CONTINUOUSLY|-|*|-|+|
|+ SCORE|3|*|2|5|
|- SCORE|1|*|2|0|
|TOTAL|16|*|4|23|

The best design selected is  design Idea 04
![](https://github.com/f-division-2019-2020-odd/Repo-10/blob/master/123.jpeg?raw=true)


## justifications of pugh chart

|design/idea no.|objective|score given|justification|
|--|--|--|--|
|1|SAFETY|+|As it has closed vessel it is safe for user to put his hands.|
||CRUSH BOTH KIND OF CUPS IN LESS TIME|+|Shredders are powerful compared to blades hence cuts cup in less time.|
||PORTABLE|+|It has wheels which helps in portability or movement of machine.|
||WORK CONTINUOUSLY|-|As the machine gets heated quickly it cannot work continuously. |
|2|SAFETY|*||
||CRUSH BOTH KIND OF CUPS IN LESS TIME|*||
||PORTABLE|*||
||WORK CONTINUOUSLY|*||
|3|SAFETY|+|AS IT HAS LID ON THE TOP SO THERE IS HARM TO THE BODY|
||CRUSH BOTH KIND OF CUPS IN LESS TIME|-|AS IT HAS BLADES THERE IS CHANCE OF JAM OF PLASTIC CUPS IN BLADES|
||PORTABLE|+|DUE TO PRESENCE OF WHEEL AND LIGHT WEIGHT WE CAN MOVE FROM ONE PLACE TO ANOTHER|
||WORK CONTINUOUSLY|-|DUE TO SLIPPING OF BELT IT CANNOT WORK CONTINUOUSLY|
|4|SAFETY|++|As there is a closed lid nobody will be able to put their hands inside.  |
||CRUSH BOTH KIND OF CUPS IN LESS TIME|+|It uses both rolling and cutting through blade so it can be used to crush both plastic and paper cups. |
||PORTABLE|+|As it has wheels at its base and is light makes it easy to move.|
||WORK CONTINUOUSLY|+|As it is powered by dc motor it can work continuously without stopping.|

## Component heirarchy 
1. DC motor
1. Roller 
1. wheels
1. Sensor

## SUBSYSTEM LIST
![](https://github.com/f-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(14).png?raw=true)
![](https://github.com/f-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(11).png?raw=true)


## SYSTEM INTERACTION DETAIL TABLE 
Interaction details
Material interactions:solids there is a change in a state from one subsystem to other.

Energy interactions : Electric energy,in the process of crushing of cups electrical energy is converted to mechanical energy.

Data interactions : Signals ( displaying the number of cups crushed, alerting the user etc) that must be processed from one subsystem to next subsystem. 

Spacial interaction: Geometrical dimensions proper working and tolerance to different conditions .

## Sensing and Beginning the process
|INTERACTION|PUT A CUP|SENSE A CUP|
|--|--|--|
|Energy interaction|NO|YES|
|Data interaction|NO|YES|
|Material interactions|YES|YES|
|Spatial interactions|YES|YES|

To put a cup in the machine so that it could sense and start the operation material interaction is required.To sense a cup and transmit the data , data interaction takes place . Energy interactions are required only to run the sensor.Spatial interactions are necessary.

## Crushing process 
|INTERACTION|Start crushing |Indicate the completion of process|
|--|--|--|
|Energy interaction|YES|YES|
|Data interaction|NO|YES|
|Material interactions|YES|NO|
|Spatial interactions|YES|YES|

To Start crushing the energy is needed so energy interaction are necessary and to run a display energy is needed.Data interactions are necessary for transmitting the information.Material interactions are obviously there for Crushing .
Spatial interactions takes place in both Crushing and indicating process.

## User interaction 
|INTERACTION|Display statistics |Alerting the user after the bin is full|
|--|--|--|
|Energy interaction|YES|YES|
|Data interaction|YES|YES|
|Material interactions|NO|YES|
|Spatial interactions|NO|NO|
 
To display the statistics and alerting the user energy interaction is very much necessary. To display the statistics the data interactions is necessary. The material interactions are obviously necessary for both displaying the statistics and altering the user. Spatial interactions are necessary for both displaying the statistics and altering the user. 

##COMPONENT HIERARCHY

|COMPONENTS|PRICE|
|--|--|
|DC MOTOR|RS175 |
|BLADES|RS18(1 PIECE)|
|ACRYLIC SHEET|RS250|
|MESH|RS228|
|BUZZER|RS30|
|IR SENSOR|RS360(2 PIECES)|
|ROLLER|Rs600|
|LED DISPLAY|RS292|
|WHEELS|RS349|
|TOTAL|RS3000|

