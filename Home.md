# Welcome to the NerfSerial_Turret wiki!
![nerf_TURRET_small](https://github.com/user-attachments/assets/1f39f5b5-873f-41e2-b42b-aafae0525761)
![nerf_TURRET2_small](https://github.com/user-attachments/assets/0cece6cd-b010-4266-8c01-4e65d1689786)

## Project Description
 Nerf targeting system using object detection. Users can choose a type of object to lock-in as targets

## Basic Flow
Object detection using OpenCV+ Yolov4 running on PC/SBC --> Position of target is captured --> Position passed to arduino via Pyserial 




## Materials and Parts for Turret

You can print or assemble a turret that will move a nerf gun mounted with camera along an X and Y rotation. I opted to design mine using Fusion 360. I will share the design later however here are the basic parts
1.  Up/Down Turret
<img width="330" alt="image" src="https://github.com/user-attachments/assets/88c39c06-d74c-4057-9ed6-358ac89ebc7e">


> *  Turret frame, Gears and Bearings
> *  MG 996R Servo motor
2.  Rotating Platform for left and right movement
<img width="429" alt="image" src="https://github.com/user-attachments/assets/0df999b0-0f88-4d67-8527-a99a68616fcb">   
<img width="401" alt="image" src="https://github.com/user-attachments/assets/3b1bfca7-0b4c-4c2e-ab51-52e5e494c879">


> * Stepper motor or SG90 Servo Motor
> * Platform, gears and bearings
3. Arduino Uno + Adafruit Motor Shield

## Wiring
Basic wiring is illustrated here below

<img width="868" alt="image" src="https://github.com/user-attachments/assets/4e2cec3d-fd0a-4e59-b1da-b03e4fcc9c4e">

## Arduino Code

NerfSerial_Turret_all_servo/NerfSerial_Turret_all_servo.ino

## Python Code

Object Models can be replaced with a more accurate one OR can be substituted with a facial detection model

object_detect/Object_Detection_Development.ipynb

## Re-designed Hardware 3D model is now Available

Redesigned nerf gun and turret to make it more durable. Used metal brackets available from IKEA and only printed smaller parts

<img width="407" alt="image" src="https://github.com/user-attachments/assets/df17216f-eeea-478d-b9b2-bfd92c07590e">
