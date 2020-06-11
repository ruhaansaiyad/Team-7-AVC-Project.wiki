# Review of core code

The core maze is relatively simple requiring the robot to follow a white line from start to finish. The maze includes multiple images and walls but these are placed away from the line so are not hazards that need to be accounted for.

**Requirements for core code:**
* Follow a straight white line 
* Navigate basic twists and bends in the line
* Reach the end of the course by following the line

The core code in its current state is able to follow the line to a fairly accurate degree. The robot travels fast when the line is straight and slows down to navigate corners. The robot is able to navigate corners effectively and slows down appropriately. In 100% of my tests, the robot was able to navigate the course and reach the end successfully. I tried altering the maze file keeping the maze complexity to the same level and the robot was still able to effectively navigate these varying maze layouts.

**What the code can do:**
* Move faster and navigate correctly during straight sections of the line
* Slow down and effectively navigate twists and bends in the line
* Reach the end of the course by following the line consistently 

In conclusion, the core code in its current state is able to meet all of the criteria required for the core section of the assignment. The code is well written and documented so it can easily be built upon for the challenge section. At this stage, this code is ready to develop further to include the functionality that is required for challenge criteria.