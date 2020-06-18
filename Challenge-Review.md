# Review of challenge code

The Challenge scenario maze is quite different from the previous two mazes. The layout is a more traditional maze setup with the path being the space between two walls. There is no white line in this maze so the implementation of challenge will have to rely on detecting the walls of the maze. The maze itself is relatively simple in the provided challenge.txt file and does not include any islands within the maze. The robot will have to be able to navigate this maze as before to reach the flag at the end. 

**Requirements for challenge code:**
* Navigate straight sections of the maze.
* Navigate corners of the maze.
* Navigate intersections appropriately.
* Turn around at a dead end.
* Successfully Reach the end of the course.

The method used to navigate the maze for challenge is similar to the method used for the completion section. The robot will attempt to locate and stick to a left hand wall of the maze similar to how the code for the other sections would follow the white line. Following the left hand wall, the robot simply needs to travel forward navigating corners to reach the end of the maze. This again relies on the idea that following the left hand wall of a maze will always lead to the finish. This method works well as the left hand wall can be treated as a simple line that is followed to reach the end. In my testing I found that the robot was able to successfully able to navigate and reach the end of a variety of maze layouts consistently.

**Video of the code running:**
![](https://i.imgur.com/OP6kUPZ.gif)

**Path of the robot:**
![](https://i.imgur.com/fWi5o7p.png)

**What the code can do:**
* Find and follow the left wall of the maze
* Navigate corners effectively.
* Navigate intersections appropriately.
* Reach the end of the course by following the left hand wall of the maze without error.

In conclusion, the challenge code is able to meet all of the criteria required for the challenge section of the assignment. The code works effectively with the simple principles of solving a maze to provide a simple navigation tactic that works well for this scenario.