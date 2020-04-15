# 3D Modelling

## Body
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(26).png)

## Servo motor
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(20).png)

## Pen clamp
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(22).png)



## Cylinder
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(23).png)

## Stepper motor
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(24).png)

## Clamps
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(25).png)

## Pen holder 
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(29).png)
## Final Assembly
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(27).png)



# Circuit Diagram
## Subsystem 1
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/subsystem%201.jpg?raw=true)

## Subsystem 2
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/subsystem%202.jpg?raw=true)
 
## Subsytem 3 and Subsystem 4
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/subsystem%203.jpg?raw=true)

## Entire System
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Circuit.png?raw=true)


# Flowchart
## Subsystem 1
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/SUBSYSTEM%201.png?raw=true)

## Subsystem 2
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/SUBSYSTEM%202.png?raw=true)

## Subsystem 3
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/SUBSYSTEM%203.png?raw=true)

## Subsystem 4
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/SUBSYTEM%204.png?raw=true)

### Entire System
![](https://github.com/N-Division-2019-2020-Even/Repo-11/blob/master/Screenshot%20(35).png)


# Bill Of Materials
|Sl.No|Part Name|Material with which the part is made up of|Specifications of the part|Quantity required|Fabrication Process(If required)|
|-|-|-|-|-|-|
|1.|Base of Body|Acrylic Sheet|(30×42×2)cm|1|Laser Cutting and bending|
|2.|Housing for Micro controller|Acrylic sheet|(10×10×10)cm|1|Laser Cutting|
|3.|Pen Holder|Foam Sheet|Foam sheet of size (10×10)cm|1|---|
|4.|Micro Servo motor|---|9 gm;360°;60 rpm|1|---|
|5.|Stepper motor|---|60 rpm|2|---|
|6.|Digital sensor (or IR sensor)|---|Small|1|---|
|7.|L-Clamps|Steel|To hold stepper motor|3|---|
|8.|Display screen|LCD|5 inches display|1|---|
|9.|Buzzer (Mini)|Wired|90 DB|1|---|
|10.|Stepper driver|---|A4988|2|---|
|11.|Micro controller|Arduino Mega|AT2560|1|---|
|12.|Screws|Steel|40 mm in length|3|---|
|13.|Nuts|Steel|40 mm|3|---|
|14.|Rubber Bands|---|Small|30|---|
|15.|LED bulb|---|Small|1|---|
|16.|Wires|---|---|1|---|
|17.|Male to Male Connector Wires|---|---|30|---|
|18.|Female to Male Connector Wires|---|---|40|---|
|19.|Battery|---|12 V|1|---|
|20.|Screws|Steel|10mm,20mm|25 each|---|


# Motor Sizing
## Number of Servo Motors used: 1 micro servo
### Torque produced= 1.8 kgcm
### Speed of servo motor= 60 rpm

## Number of Stepper Motors used: 2
### Torque produced by each motor= 2 kgcm
### Steps/Revolution= 200
### Number of steps/revolution= 4
### So, speed= 200/4= 50 ~ 60 rpm
### Speed of stepper motor= 60 rpm


# Battery Sizing
### Maximum current drawn by a stepper motor = 400 mA
### Maximum current drawn by a micro servo motor= 200 mA
## Total Current Drawn = (Current drawn by each motor * No of motors)* Running Time
### I = {(200 * 1)+(400 * 2)} * 5
### I=5000 mAH
### I = 5 AH

So, the proper battery to be used is 12V-7.5 AH.