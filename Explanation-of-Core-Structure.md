# Explanation of Core Structure

Core is the scenario whereby the robot is tasked with following a white line. This line contains both straights and curves, and the robot must successfully navigate itself along this line, without losing track of it, all the way to the end. At this stage, no real obstructions are present in the path of the robot unless it were to fully leave the line.

## ImageProcessing.hpp
### Image Processing Class file
Gets an image and processes it to find the line. It looks at the center row of the image and checks for any white pixels and returns an array of binary representing whether a pixel is white or not white. 

## robot.cpp
### Robot Class File and Main Routine
It starts a forever loop that takes a picture of the track. The picture is sent to the image processing which receives an array of 0,1 which represents if a pixel is white or not. From this, the error from the center is calculated and which is used to adjust the robot so the line is in the center of the screen.

## robot.hpp
File with the functions used to connect to the server and process the images. 