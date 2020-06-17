# Explanation of Challenge Structure

## ImgProcess.hpp
### ImgProcess Static Class - Where all the image analysis is performed.
#### getCenterRow method
It looks at the center row of the image and checks for any white pixels and returns an array of integers representing the color of the pixels. White pixels are represented using 1 and red pixels uses 2, any other colors are 0. A straight line directly in front of the camera would for example return a grid of zeroes with 1s in the middle.
 
#### getExit method
Looks at the outer edge of the image and searches for white pixels and checks the direction of the line (left, up, or right). Usually, only one edge should have any white pixels in it. If the road splits at an intersection, the left-most exit will be chosen because of the idea that most mazes can be solved eventually by following the left wall. 

#### hasWalls method
Looks at the left and bottom left edges for any red pixels which indicate a wall. 1 is returned if there is and 0 is returned if there isn't.

#### getWallCurve method
Returns the angle of the wall when making a left turn. The greater the angle, the greater the robot will turn before looking for the wall again. 

#### hasObstacle method
Checks if there is a wall really close to the robot. If there is then the robot will reverse. 

## robot.cpp
### Robot Class File and Main Routine

#### main function
Starts up the robot and initializes all processes.

#### start method
The robot is initialized and a forever loop is created. In that loop, a picture of the track is taken and sent to the ImgProcess class to be processed. The robot first needs to determine if there is a line or a wall that they can follow.

#### followLine method
If there is a line, it will follow it by collecting data on the line exits and the colored pixels in the center row of the image and calculates the error that allows the line to remain in the center of the camera. This error is returned. 

#### followWall method
If there is wall, it will use data based on red pixels to maintain a constant distance from the left wall. The method also adjusts for obstacles directly in front of the robot and will reverse itself in order to overcome it.  

#### adjust method
This method is responsible for adjusting the head of the robot so it is able to follow the line around sharp corners. It takes the direction of the perceived 'exit' or end of the line, and adjusts the robot so that it will face that exit by chipping it to the left and right. If there is no exit, such as a dead-end, then the robot turns to the right until a Uturn is done.

#### getError method
Based on the PID algorithm, this method's purpose is to calculate the amount of error that the robot has from its target. It requires the image, the target and a color. The target is the x coordinate that the specified colored pixels should be.

This is used in 2 contexts, following the line and following the wall. When following the line, the target is to get the white pixels to the center of the image and so it is calculated by finding how far the white pixels are from this center. When following the wall, the target is a value on the left robot such as 24px (the target chosen). The goal should be to have the red pixels at that coordinate.  

This method uses in the start loop allows for the position of the robot to always be corrected to the ideal position. 

#### move method
Uses the error data from the getError method to move the left and right wheel of the robot.

## robot.hpp
File with the functions used to connect to the server and process the images. 