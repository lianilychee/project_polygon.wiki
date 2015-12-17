Welcome to project_polygon!

In a month and a half, we created a robotic swarm in which each individual agent moves to represent the vertex of a regular polygon whose number of sides equals the number of swarm agents.

VIDEO: NEATOS FORM POLYGON VERTICES

![triangle](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/goal-3.jpg) ![square](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/goal-4.jpg)

In this project, our final for the course [Computational Robotics](https://sites.google.com/site/comprobo15), we explored swarming behavior and built upon prior knowledge to delve more into localization and the ROS framework.  Here were a couple of swarming behavior inspirations: [example 1](https://www.youtube.com/watch?v=t4elmvcMpBQ), [example 2](https://www.youtube.com/watch?v=t4elmvcMpBQ).

Our swarm agents were modified Neato robots outfitted with Raspberry Pis and cameras.

### Process overview

Summary of steps we took to accomplish this project:

1. Figure out ways to connect to multiple robots, subscribe, and publish to multiple robots.

2. Research algorithm/paper and found a paper by Lorenzo Sabattini, Cristian Secchi, and Cesare Fantuzzi: Arbitrarily shaped formations of mobile robots: artificial potential fields and coordinate transformation. The paper perfectly aligns with our goal: forming polygon with robots.

3. With the helpful equations from the paper, we create simulation using matplotlib. Although this simulation is not exactly 4. the same as in the real world, it was helpful in debugging. 

5. Figured out how to translate robots from point A to point B. 

6. Simulate polygon formation behavior in Gazebo.

7. In Gazebo, we were able to figure out how to connect to multiple robots and moving robot from point A to point B.

8. Modify Ar_Pose to localize robots in common reference frame with AR markers.

9. Test in real life and tune parameters.
