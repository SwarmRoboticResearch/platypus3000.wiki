# Simulation
To simulate a robots physical properties like mass, acceleration and friction and its interaction with the environment like collisions, the physics library <a href=http://www.jbox2d.org/>JBox2D</a> is used. This physics library is optimized for speed, but its accuracy is sufficient since the robot's geometry is as simple as a round disk. JBox2D allows the simple integration of static and dynamic obstacles within the environment. Furthermore, its ray-casting, collision detection and spatial querying features allow for an efficient implementation of the robots sensors and communication capabilities. A robot within the simulator has the following sensors, communication capabilities and actuators:

* Sense of the neighbors relative position and bearing, where neighbors are robots within line if sight and not further away than 1m.
* Sense for collisions between their own body and other bodies with in the simulation environment. This includes the position on their body where the collision occurred.
* Ability to send and receive directed and broadcast messages to and from their neighbors.
* Ability to control their LED's colors.
* Ability to control the robot's movement.

The features are presented to the user of the simulator using an interface. To gain control over a robot, a robot controller has to be implemented consisting of an initialization and a control loop function. The robot interface is passed as an argument to the control loop where it can be used to implement the robot's behavior. In each step of the simulation, the physics engine is advanced, the neighborhood graph is updated, the communication messages are propagated amongst the robots, robot collisions are computed, the steering vectors of the robots are transformed into physical forces  and the control loops of the robot controllers are executed once. Each of these steps simulates 1/60 of a second.

## Neighborhood
The real R-One robots sense their neighbor's orientation, bearing and distance based on their directed IR communication interfaces. In the simulation this relation is reversed: The IR communications simulation is based on the neighborhood set of a robot. It is faster to send messages within a neighborhood graph that was extracted from the swarm configuration using the physics engine than to simulate the properties of modulated IR lights. In each simulation step the swarm's communication and neighborhood graph is computed based on the distance and line of sight constraints discussed in Section~\ref{sec:preliminaries:model:cgt}. To test for line of sight between any two robots, a virtual ray is cast from one robot to the other. If the ray hits any third object, line of sight is not given. To check the distance constraint for all n^2 pairs of robots with complexity less than $O(n^2)$, a rectangular range query selects only a small subset of potentially close robots. The query is posed to a spatial data structure provided by the physics engine at a cost of O(log(n)).
<p>
<img src="./figures/range-query.png" alt="Range Query Figure" width="500">
Figure 1: Some robots might fall into the range query (red square) but are still not in the range of the robot highlighted in blue
</p>
Since the query is a square and the robot's sensor range is of circular shape, some robots in the queries corners might still fail the distance constraint as shown in Figure \ref{fig:range_query}. Therefore, the robots within the query result still need to be filtered based on the precise distance. This can be done in $O(1)$, because only a constant number of robots fit inside the range query. This way the unit disc graph of the robot swarms configuration can be found in $O(n \log n)$ time. The unit disc graph is then thinned out by checking every edge for line of sight using a ray-cast.
<pre>
computeNeighborhood(Robot r)
  neighborhood := rangeQuery(rect);
  ForAll n in neighborhood Do
    If dist{r, n} > range Do
      neighborhood := neighborhood \ n;
    ElseIf !lineOfSight(r, n) Do 
      neighborhood := neighborhood \ n;
  Return neighborhood
</pre>
The swarm's communication graph is computed by combining the neighborhoods into a single graph. To avoid duplicate ray casts, the ray-cast results are cached during each time step. The information about a robot's neighborhood is then presented through the robots interface as a list of neighbor views. Each neighbor view contains the neighbor's ID and its pose relative to the observer.

## Communication
As already mentioned, the messaging system is build on top of the neighborhood graph. The robot interface provides two functions to send messages: _void send(message, id)_ and _void send(message)_. The former is used to send messages to specific robots in the neighborhood; if the robot with the given ID does not lie within the neighborhood, the message is lost. The latter is used for broadcasts, which means that the message is sent to all neighbor robots. Incoming messages are stored within a queue of fixed length to simulate the limited storage space of the R-One robots. If the incoming message queue is full, any further messages are discarded. This queue is presented via the robots interface as a list of messages to the controller. After each time step the message queue is cleared. As a consequence the robot controllers need to process the received messages immediately. Each message consists of the message payload, the sender's ID and the destination's ID (if it is not a broadcast message).

## Collisions
JBox2D already supports the detection of collisions, so that we only have to process the position of the collision and the disappearance of the collision. Collisions are saved in a queue and only the oldest collision is readable for the robot controller. If a collision disappears, it is removed from that queue and if it was the oldest collision, the sensed collision is the next one in the queue.

The constraint of only sensing the oldest collision has been made because the R-Ones sense collisions through the shifting of a ring around it. However, it is very easy to modify the simulation to allow the controllers to sense all collisions.

## Movement
As implementing a two wheel movement in JBox2D needs a lot of overhead, we wrapped the movement control to prohibit e.g. too high velocities or driving sidewards.
Each 2D velocity vector is first transformed into a constrained 1D velocity and angular velocity, as described in Sec.~\ref{sec:preliminaries:model:vm}.
The velocity of the robot object in the physic engine is then overwritten by a velocity vector into its actual orientation and the angular velocity of the previous step.

