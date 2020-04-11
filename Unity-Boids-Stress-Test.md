![](https://github.com/IainHarrison/Boids/blob/master/Images/Opening%20Image.png)
## Brief Description
Boids is a type of algorithm which models flocking behaviour that can commonly me seen in nature, the most common example being birds and fish.
There are 3 widely agreed upon rules for the boids algorithm 
 1.	**Boids try to travel to the centre of mass of neighbouring boids**
 2.	**Boids keep a small distance away from other objects including but not limited to other boids**
 3.	**Boids will try to match their velocity to neighbouring boids**

Boids are an Artificial intelligence designed to mimic nature, the Technique used to do this can be split up into three main components Cohesion, Alignment and Separation.


### **Cohesion**

Cohesion is used to satisfy the first of the three rules “Boids try to travel to the centre of mass of neighbouring boids” this is done by taking the current position of the boid and checking how many other boids are in its range, then computing the average position of the boids in range and moving towards that computed area. 

![](https://github.com/IainHarrison/Boids/blob/master/Images/Cohesion.png)


### **Alignment**

Alignments purpose is to handle the third rule “Boids will try to match their velocity to neighbouring boids” just like Cohesion alignment starts be getting all the other boids in its range the then it gets all of those boids velocity’s and adds them to an average, this average is then divided by the amount of boids in range to return the target velocity.
![](https://github.com/IainHarrison/Boids/blob/master/Images/Alignment.png)

### **Separation**

Separation covers the second rule of boids “boids keep a small distance away from other objects including but not limited to other boids” separation checks what boids are within its range then compute the distance away from all of the boids and apply repulsion if needed. 
![](https://github.com/IainHarrison/Boids/blob/master/Images/Separation.png)

### **Evaluation Proposal**
Implement boids into a unity project and test the optimal amount of boids I can have in the scene whilst having a good stable framerate, and what parameters the boids should have to improve upon the framerate.


### **Relevance**

Boids are a popular algorithm originally created by Craig Reynolds in 1986 to imitate the flocking behaviour of birds. Boids have been used in the gaming industry to mimic natural looking organisms like fish and birds, but perhaps one of the most well known use of the Boids algorithm was in half-life where it was used to control a swarm of flying alien creatures.

The University of Stanford uploaded a project diagram page (Stanford, edu) on Boids and information on how to compute them the resource is informative and helpful.


•	**Craig Reynolds the original creature of the Boids algorithm** http://www.red3d.com/cwr/



•	**Half-Life – Boid AI Flocking Behaviour** https://www.youtube.com/watch?v=ucPLCf05VrI



•	**University of Stanford edu Boids** https://cs.stanford.edu/people/eroberts/courses/soco/projects/2008-09/modeling-natural-systems/boids.html



•	**Vergenent conrad Parker – boids** http://www.vergenet.net/~conrad/boids/






### **Comparing amount of boids to framerate**

each boid is a fish model with 710 Triangles https://sketchfab.com/3d-models/low-poly-fish-372cf57211e2429bb53e9863fc603596 has a max velocity of  6 units, each boids Cohesion radius is 5 units, each boids Alignment radius is 6 units, each boids Separation radius is 0.3 units and have a Repulsion of one unit. The framerate is captured after all boids have flocked together into one flock as that is when the framerate is at its lowest and most stable. And an average is taken after 2 minutes of observation. 
![](https://github.com/IainHarrison/Boids/blob/master/Images/BoidAmountToFPS.png)
![](https://github.com/IainHarrison/Boids/blob/master/Images/InUnity%20ScreenShot.png)


