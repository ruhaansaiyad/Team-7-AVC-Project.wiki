# Review of core code

**Preface**
The concept of a fully autonomous vehicle has always been up in the air of the engineering field. Today, while we have yet to cross the gap completely, we are still remarkably close. This assignment (while originally involving a physical vehicle) is a rough digital recreation of the technology behind that idea. In it, we must code a digital representation of a vehicle robot such that it can navigate itself from the start to the end of the maze before it.

The core scenario maze for example is relatively simple, all the robot has to do is follow a white line from start to finish. The field includes multiple images and walls as additional obstacles, but these are more for if the robot deviates rather than actual obstructions at this point.

**Requirements for core code:**
* Follow a straight white line 
* Navigate basic twists and bends in the line
* Successfully Reach the end of the course by following the line with some degree of accuracy

The core code in its current state is able to follow the line to a fairly accurate degree. The robot travels fast when the line is straight and slows down to navigate corners, much like how an actual car would. The robot is able to navigate corners effectively and slows down appropriately. In 100% of our tests, the robot was able to navigate the course and reach the end successfully. Attempts at altering the maze file while keeping the maze complexity to the same level showed that the robot was still able to effectively navigate these varying maze layouts.

**Video of the code running:**
![](https://i.imgur.com/kmJL6LN.gif)

**Path of the robot:**
![](https://i.imgur.com/MuRvyT9.png)

**What the code can do:**
* Automatically adjust speed for different sections of the line, such as curves and straights.
* Slow down and effectively navigate twists and bends in the line
* Reach the end of the course by following the line consistently and without error.

In conclusion, the core code in its current state is able to meet all of the criteria required for the core section of the assignment. The code is well written and documented so it can easily be built upon for the completion and challenge sections which require more complex algorithms to navigate. It is but a rough foundation, but it will serve well for what will eventually be built upon it.