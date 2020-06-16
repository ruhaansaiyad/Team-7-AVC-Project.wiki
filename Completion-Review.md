# Review of completion code

The Completion scenario maze is more complex than the core scenario maze in multiple ways. The completion maze has sharp 90° turns rather than smooth turns and includes multiple intersections some of which lead to dead ends. Therefore, there must be some system in place to deal with branching paths and dead ends that will guide the robot to the end of maze. The completion maze does not include any obstacles that are within the cameras view so will not need to be accounted for.

**Requirements for completion code:**
* Follow a straight white line 
* Navigate basic twists and bends in the line
* Navigate intersections appropriately.
* Turn around at a dead end.
* Successfully Reach the end of the course by following the line

The completion code builds on the pre-existing core code so navigates strait and corner sections of the line effectively. When the robot reaches an intersection it picks the left most exit. This is a common way of solving a maze and works well for the completion scenario mazes. The robot must be able to turn around at a dead end but this was never required with the supplied completion maze using the left exit method. From my testing the robot is able to turn around and re-find the line after reaching a dead end consistently as shown in the video below:

![](https://i.imgur.com/MLXI4vK.gif)

**Video of the code running:**
![](https://i.imgur.com/5LnshVs.gif)

**Path of the robot:**
![](https://i.imgur.com/DJPvs5F.png)

**What the code can do:**
* Navigate basic twists and bends in the line
* Navigate intersections appropriately, turning left each time.
* Turn around at a dead end.
* Reach the end of the course by following the line consistently and without error.

In conclusion, the completion code is able to meet all of the criteria required for the completion section of the assignment. I believe further work can be done to improve on this section but, any further changes would be additional functionality that is not necessarily required. 