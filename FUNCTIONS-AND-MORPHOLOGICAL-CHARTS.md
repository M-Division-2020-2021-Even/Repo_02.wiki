Table 1: List of all identified functions
|SL.NO|FUNCTIONS|
|-----|---------|
|1|Take the bottle from the user
|2|Move the bottle|
|3|Sense the height of the bottle|
|4|Sort based on the height|
|5|Move the sorted bottle|
|6|Punch or place the Sorted bottle|
|7|Indicate process completion|

## ***FUNCTION TREE***



## ***SUBSYSTEM IDENTIFIED***
Item Handling|Item Sorting|Indication|
|------------|------------|----------|
|Place the bottle|Sensing the bottle|Process complition|
|Move the bottle|Move the sorted bottle|Machine on/off|
|               |Place the sorted bottle|Sound/light|




## ****Establishing Means –Morphological Chart****


|SL.NO|SUBFUNCTION|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|-----|---------|--------|------|------|------|
|1|Take the bottle|Manually|Dropper|Mechanical arm|-----------|
|2|Move the bottle|Conveyor belt|Slack Chain conveyor|Spiral conveyor|Gravity conveyor|
|3|Sensing the height of bottle|IR Sensors|Ultrasonic sensors|PIR sensors|-----------|
|4|Sort based on height|Arduino Uno|Rasberry pie|-----------|-----------|
|5|Move the sorted bottle|Roller conveyor|Pneumatic conveyor|Conveyor belt|-----------|
|6|Place the bottle after sorting|Stepper Motor|Pistons|-----------|-----------|
|7|Process completion|Beeper|Small led lights|Buzzer|Led screen|