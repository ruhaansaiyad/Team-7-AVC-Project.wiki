# Explanation of Core Structure
<!--
Note: Please commit this text once PID approved, remove previous text and <!-- ->
## ImageProcessing.hpp
### Image Processing Class file
Gets an image and processes it to find the line. It looks at the center row of the image and checks for any white pixels and returns an array of binary representing whether a pixel is white or not white. 

## robot.cpp
### Robot Class File and Main Routine
It starts a forever loop that takes a picture of the track. The picture is sent to the image processing which receives an array of 0,1 which represents if a pixel is white or not. From this, the error from the center is calculated and which is used to adjust the robot so the line is in the center of the screen.

## robot.hpp
File with the functions used to connect to the server and process the images. 
-->
## main.cpp
### Main Routine
Creates a robot and starts main loop.

## ImageProcessing.hpp
### Image Processing Class file
Gets an image and processes it to find the line. It looks at the center row of the image and checks for any white pixels. From this it determines where the center of the line is from those pixels and returns the center of the line.

## Robot.hpp
### Robot Class File
Runs a forever loop that takes a picture of the track. The picture is sent to the image processing which receives the center of the line. From this, the offset is calculated and which is used to adjust the robot so the line is in the line of the screen.

## helper.hpp
File with the functions used to connect to the server and process the images. 