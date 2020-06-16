# Explanation of Completion Structure

## ImageProcessing.hpp
### ImageProcessing Class - Where all the image analysis is preformed.
#### getCenterRow method
It looks at the center row of the image and checks for any white pixels and returns an array of binary representing whether a pixel is white or not white. Imagine if every pixel were replaced with number '1' for white or '0' for not white. A straight line directly in front of the camera would for example return a grid of zeroes except for the ones straight down the middle. 
#### getExit method
Looks at the outer edge of the image and checks for if the line splits into more than 1 path. Ordinarily, only one edge should have any white pixels in it. If another edge registers white pixels, then that means that there is more than one line to follow at that juncture. I accordance with standard maze navigating, the robot will always try the left-most path first 

## robot.cpp
### Robot Class File and Main Routine

#### main function
Starts up the robot.

#### start method
The robot is initialized and a forever loop is created. In that loop, a picture of the track is taken and sent to the ImageProcessing object to be processed. The data received from ImageProcessing are the exits and the array of the coloured pixels in the center row of the image. This is used to adjust the robot to an exit and move towards it. 

#### adjust method
It takes the direction of the exit and adjusts the robot so that it will face that exit by chipping it to the left and right. If there is no exit, then a Uturn is done.

#### getError method
Uses the PID algorithm to calculate the error of the robot from the center of the line. A self correcting feedback loop essentially that constantly takes in the position of the line from the camera image and corrects the heading if necessary.

#### move method
Uses the error data from the getError method to adjust the robot so that the center of the line is aligned with the center of the robot. 

## robot.hpp
File with the functions used to connect to the server and process the images. 