# Welcome to the NerfSerial_Turret wiki!
<img width="268" alt="image" src="https://github.com/user-attachments/assets/721bb2a3-88ab-4869-b10b-ed6390767b6d">

![nerf_TURRET2_small](https://github.com/user-attachments/assets/0cece6cd-b010-4266-8c01-4e65d1689786)

Youtube Demo
[<img width="836" alt="image" src="https://github.com/user-attachments/assets/1e6ea086-c9ac-420f-9d36-38066e311e63">](https://youtu.be/eleo84mgtWE)


## Project Description
 Nerf targeting system using object detection. Users can choose a type of object to lock-in as targets

## Basic Flow
Object detection using OpenCV+ Yolov4 running on PC/SBC --> Position of target is captured --> Position passed to arduino via Pyserial 




## Materials and Parts for X-Y Turret and Balista

You can print or assemble a turret that will move a nerf gun mounted with camera along an X and Y rotation. I opted to design mine using Fusion 360. I will share the design later however here are the basic parts

<img width="231" alt="image" src="https://github.com/user-attachments/assets/eb924de4-2651-4fcb-b682-612e622f59df">

<img width="266" alt="image" src="https://github.com/user-attachments/assets/69fccfae-561d-499b-bccf-9c92ff7ad7e8">



> *  Turret frame, Gears and Bearings
> * Steel Bracket from Ikea, recycled PLA spool
> *  MG 996R Servo motor
> * Stepper motor or SG90 Servo Motor
> * Nerf Rival Balls, Small belt pulley
> * 6V DC motors
> * 3D printed Parts

3. Arduino Uno + Adafruit Motor Shield OR DIY Arduino Shield composed of DRV8833 and Mosfets

## Wiring
Basic wiring is illustrated here below. 

<img width="868" alt="image" src="https://github.com/user-attachments/assets/4e2cec3d-fd0a-4e59-b1da-b03e4fcc9c4e">

Note: Wiring for DIY PCB will be added later

## Arduino Code

Code when using standard adafruit motor Shield:

NerfSerial_Turret_all_servo/NerfSerial_Turret_all_servo.ino

Code when using mosfet + DRV8833 h-bridge:

NerfSerial_Turret_all_servo/NerfSerial_Turret_no_shield.ino

## Python Code

Python Codes for Object Detection, Tracking and Shooting:

object_detect/Object_Detection_Development.ipynb

Python codes for Facial detection, Recognition, Tracking and shooting:

object_detect/ugly_detect_and_Shoot.ipynb

Note: Object detection Models can be replaced with a more accurate one. Facial recognition data collection and training is added in the notebook file
