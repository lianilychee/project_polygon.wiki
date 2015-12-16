## FINAL SYSTEM

Accurate and precise localization - knowledge of each agent’s position and heading in relation to the world frame - is critical for each agent to successfully calculate and navigate to its destination.  To do this, we executed ground-truth localization.

### Reconciling Coordinate Frames

Each Neato is outfitted with an upwards-facing camera to track ceiling-mounted fiducials.  Six unique fiducials are placed throughout the ~10' by ~14' arena.  The package [```ar_tools```](http://github.com/lianilychee/ar_tools) calculates the bot's position and heading by comparing the seen fiducial a library of fiducials.

![arena](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/arena.png)
_Top view shot of environment with fiducials overlaid._

```ar_tools``` was originally set up for a single bot.  Our fork reconciles individual agents' coordinate frame tranforms into a single world reference frame, called ```STAR```.   

![tf frame](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/tf_modded)
-> _Modified (current) TF frame._ <-

### Camera Calibration

Each Neato's camera is slightly different, in terms of both characterization and mounting.  These differences, although seemingly minute, greatly affect localization quality.

## PROCESS

Before we integrated AR localization of robots in the world frame, we were using the ```odom``` frame, computed based on wheel odometry.  We had to start all the robots in a line and we were not able to start them in different location. 
