Our code consists largely of object-oriented ROS nodes and helper scripts to simplify the process of running the code with multiple agents. The two main types of ROS nodes that we created were ```omniscient``` and ```agent```. There is one ```omniscient``` node running that facilitates communication among the agents. There is one ```agent``` node running per agent that received packets of information from the Omniscient node and acts based on the contents of the packets.

Below is a class/interaction diagram showing our code structure:

![](https://github.com/lianilychee/project_polygon/blob/wiki_images/wiki_images/class_interaction.PNG)

```omniscient``` knows the positions of all agents by subscribing to the topics ```/robot[n]/STAR_pose/continuous```.  Based on the agents' locations, it publishes information packets to the topics ```/robot[n]/packet```.  Each packet contains:
* three constants **k_a**, **k_b**, and **k_c** that play into our [governing equations](https://github.com/lianilychee/project_polygon/wiki/System:-Governing-Equations)
* **centroid**, the point each agent converges upon
* the radius **R** about the centroid on which the agents quit converging
* **sensing_radius**, each agent's artificially set sensing range
* an array **others** containing the locations of all agents within the sensing range.



the facilitates communication between agents by publishing information packets to each robot

```agent```