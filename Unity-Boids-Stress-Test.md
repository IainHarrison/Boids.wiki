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

The chart shows the impact that the amount of boids can have on the Frame-rate of the application.

![](https://github.com/IainHarrison/Boids/blob/master/Images/InUnity%20ScreenShot.png)
### Analysis
the chart show the curvature of the amount of boids to FPS starting from 30 boids on screen to 130, the optimal FPS would be 60 or more so with the current way the boids are setup the optimal amount of boids would be around 70, you could add more but you risk doping below 60FPS.
on one extreme at 30 boids we reach an FPS of 163 which is to fast for most monitors to visualise how ever this is still better then the other extreme shown on the graph of 130 boids which only ran at on average 20FPS visually this was quite unappealing to watch however i still would like to reach a higher amount of boids then 70 at an FPS of over 60.

### Improvments 
looking at the current code structure the boids would request information from each other boid in the scene before checking if they were within range adding all of these boids to a list, this functionality was called each frame and therefore costing the system heavily after a few iterations I have made it so the the boids get all needed information on the application start.
I will be testing the effects of this change on the FPS in addition i would also like to know how much the fish model with 710 Triangles https://sketchfab.com/3d-models/low-poly-fish-372cf57211e2429bb53e9863fc603596 has on the FPS so i will compare it to a basic unity cube.

### **Comparing amount of boids to frame-rate in the updated version and the impact of the fish model**
The setting are mostly the same as the last test for the radius's of the boids and the repulsion, the changes made to the script now handles the passing of all the boids on startup and stores it locally so that it does not need to be called on each frame.
the fish model consists of 710 Triangles https://sketchfab.com/3d-models/low-poly-fish-372cf57211e2429bb53e9863fc603596 where as the Cube model is just a basic unity cube.
Like before the data will be collected from an avarage FPS after all boids have flocked together and 2 minutes of observation.

![](https://github.com/IainHarrison/Boids/blob/master/Images/BoidAmountToFPS_ModelChart.png)
### **Analysis**

The chart shows the impact on the framerate that the boids have now that things are being handled on startup and compares the difference that the 3D model of the fish has, the optimal amount of boids I can have now in the application at any given time has increased from 70 to 120 boids whilst maintaining a stable framerate above 60FPS, although it is relatively close to 60FPS at 64FPS with the fish model and 66FPS with the box so to be safe the amount of boid could be lowered to 110 so that the application will run smoothly.

For the updated extremes we can once again see the application running above 160FPS with 30 boids or less, at the greater extreme of 130 boids the application now runs about 30FPS faster then it did before the modifications were made.

Data analysis, when looking at the data I can see that the greatest impact the 3D model of the fish had was at the midpoint of around 80 boids in the scene this would be due to the fact that the FPS drop after this point would more so be because of the calculations the boids must make with the other boids in their range being a greater amount then they were at the lower boid count, although there is still a noticeable difference in FPS towards the Low and High extremes the difference is less.






