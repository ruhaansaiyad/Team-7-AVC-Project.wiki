# Core

## main.cpp
### Main Routine
creates a robot and starts main loop.

## ImageProcessing.hpp
### ImageProcessing Class file
gets an image and processes it to find the line. It looks at the center row of the image and finds the white pixels. It determines where the center of the line is from those pixels and returns the center of the line.

## Robot.hpp
### Robot Class File
runs a forever loop that takes a picture of the track. The picture is sent to the image processing and receives the center of the line. From this, the offset is calculated and which is used to adjust the robot so the line is in the line of the screen.

## helper.hpp
File with the functions used to connect to the server and process the images. \