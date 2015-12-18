## FINAL SYSTEM

<a href="https://www.youtube.com/watch?v=8uw644GapwU" target="_blank">VIDEO: MATHEMATICAL SIMULATION</a>

<a href="https://www.youtube.com/watch?v=5KcrzOYErLw" target="_blank">VIDEO: GAZEBO SIMULATION</a>

## PROCESS

After choosing this project and beginning to work on it, we came across a very useful paper by Lorenzo Sabattini, Cristian Secchi, and Cesare Fantuzzi titled _Arbitrarily shaped formations of mobile robots: artificial potential fields and coordinate transformation_. In this paper, they did exactly what our project was aiming to do: make robots form polygons. So instead of reinventing the wheel, we decided to investigate and use the algorithm described in the paper. The general concept is that the robots are attracted to a centroid, but repelled by other robots. When these forces are balanced, the robots will be arranged in a polygon formation.

The equation for the acceleration of robot _i_ is given by the following equation:

![acceleration equation](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/accel.png)

_x<sub>i</sub>_ is the position of robot _i_ in the xy-plane, _n_ is the number of robots, and _k<sub>b</sub>_ is a tunable constant.

The _f<sub>ci</sub>_ term is the attractive force between the centroid and robot _i_ and is defined as the following:

![robot-centroid force](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/fci.png)

_d<sub>ci</sub>_ is the distance between robot _i_ and the centroid, _R_ is the set radius of the formation, and _k<sub>c</sub>_ is a tunable constant.

The summation term is all of the repulsive forces between robot _i_ and each other robot. _f<sub>aij</sub>_ is defined as the following:

![robot-robot force](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/faij.png)

![robot spacing](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/L.png)

_d<sub>ij</sub>_ is the distance between robot _i_ and robot _j_ and _k<sub>a</sub>_ is a tunable constant.

With the help of Paul, we were able to distill these down into equations for the x and y components of acceleration for each robot. To verify that this worked, we created a mathematical simulation and visualized the results using matplotlib (see image below).

<img src="https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/sim_4.png" alt="mathematical simulation" width=400>

Unfortunately, there are some assumptions made in these equations that do not hold true for our real-world system. Most notably is that the equations assume that the robots can translate freely in the xy-plane, but this is not the case for the differential drive Neatos. 

In order to move the Neatos, we needed to set a linear velocity and an angular velocity. First, we use the calculated acceleration to update the previous net velocity using the time between calculations as the timestep. We set a maximum velocity of 0.1 m/s for the x and y components of the net velocity to prevent the Neatos from driving too quickly. Then, we convert the net velocity into linear and angular velocities by setting the linear velocity proportional (k=1) to the component of the net velocity that is aligned with the robot’s orientation and the angular velocity proportional (k=1) to the component of the net velocity that is perpendicular to the robot’s orientation (see image below).

<img src="https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/forwards.png" alt="forward force" width=200>

Additionally, to prevent the Neatos from driving backwards (a potential hazard to the delicate USB port), we detect when the net velocity points behind the robot, set the linear velocity to 0, and increase the angular velocity to get the robot turned around (see image below).

<img src="https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/backwards.png" alt="backward force" width=200>