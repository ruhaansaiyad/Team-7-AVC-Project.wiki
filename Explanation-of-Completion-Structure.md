# Explanation of Completion Structure

## ImageProcessing.hpp
### ImageProcessing Class - Where all the image analysis is performed.
#### getCenterRow method
It looks at the center row of the image and checks for any white pixels and returns an array of binary representing whether a pixel is white or not white. Imagine if every pixel were replaced with number '1' for white or '0' for not white. A straight line directly in front of the camera would for example return a grid of zeroes except for the ones straight down the middle. 
#### getExit method
Looks at the outer edge of the image and checks for if the line splits into more than 1 path. Ordinarily, only one edge should have any white pixels in it. If another edge registers white pixels, then that means that there is more than one line to follow at that juncture. In accordance with standard maze navigating, the robot will always try the left-most path first until it achieves a valid route to the end.

## robot.cpp
### Robot Class File and Main Routine

#### main function
Starts up the robot and initializes all processes.

#### start method
The robot is initialized and a forever loop is created. In that loop, a picture of the track is taken and sent to the ImageProcessing object to be processed. The data received from ImageProcessing are the exits and the array of the coloured pixels in the center row of the image. This is used to determine the robot's relative angle to that of the line.

#### adjust method
This method is responsible for actually adjusting the speed of the left and right 'wheels' to induce a change in the heading of the robot. It takes the direction of the perceived 'exit' or end of line, and adjusts the robot so that it will face that exit by chipping it to the left and right. If there is no exit, such as a dead end, then a Uturn is done.

#### getError method
Uses the PID algorithm to calculate the error of the robot from the center of the line. A self correcting feedback loop essentially that constantly takes in the position of the line from the camera image and returns the data to the move method for correction if necessary.

#### move method
Uses the error data from the getError method to determine the amount of adjustment required so that the center of the line is re-aligned with the center of the robot. 

## robot.hpp
File with the functions used to connect to the server and process the images. 