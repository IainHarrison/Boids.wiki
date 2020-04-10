![](https://github.com/IainHarrison/Boids/blob/master/Images/Opening%20Image.png)
## Brief Description
Boids is a type of algorithm which models flocking behaviour that can commonly me seen in nature, the most common example being birds and fish.
There are 3 widely agreed upon rules for the boids algorithm 
 1.	**Boids try to travel to the centre of mass of neighbouring boids**
 2.	**Boids keep a small distance away from other objects including but not limited to other boids**
 3.	**Boids will try to match their velocity to neighbouring boids**

Boids are an Artificial intelligence designed to mimic nature, the Technique used to do this can be split up into three main components Cohesion, Alignment and Separation.

**Cohesion**

Cohesion is used to satisfy the first of the three rules “Boids try to travel to the centre of mass of neighbouring boids” this is done by taking the current position of the boid and checking how many other boids are in its range, then computing the average position of the boids in range and moving towards that computed area. ![](https://github.com/IainHarrison/Boids/blob/master/Images/Cohesion.png)
