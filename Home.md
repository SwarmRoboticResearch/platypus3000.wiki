From simple local behavior much more complex global behavior can emerge. Thus, it is often difficult to predict how even a simple local algorithm behaves at a global level. The most efficient way to test it is then to implement the algorithm and feed it into a simulation. There already exist a bunch of different simulators, but as we did not find any which met our requirements, we designed a new 2D swarm simulator called Platypus3000.

The custom Platypus3000 simulator, written in Java, was specifically developed to simulate robots modeled after the R-Ones. This lack of generality helped to reduce development as well as execution time of the final software because specific features of the R-Ones like directed IR communication could be efficiently implemented in higher abstraction layers instead of the physical layer.

The main features of the Platypus3000 are the following:

* Simulating swarms with up to 3000 robots on a modern computer without getting too slow.
* Simple and fast implementation of robot controllers for rapid prototyping.
* A simple GUI to inspect and manipulate the swarm.
* Tuning parameters during execution.
* Dynamic custom visualization overlays for the local state of a robot.
* Headless execution and creation of vector graphics of the swarm.

We describe the basic simulation in Sec.~\ref{sec:sim:rs}, the GUI in Sec.~\ref{sec:sim:gui}, the overlay system in Sec.~\ref{sec:sim:overlay} and the basic programming of robot controller and algorithms in Sec.~\ref{sec:sim:ctrl}.

## Robot Simulation
To simulate a robots physical properties like mass, acceleration and friction and its interaction with the environment like collisions, the physics library JBox2D \cite{jbox2d} is used. This physics library is optimized for speed, but its accuracy is sufficient since the robot's geometry is as simple as a round disk. JBox2D allows the simple integration of static and dynamic obstacles within the environment. Furthermore, its ray-casting, collision detection and spatial querying features allow for an efficient implementation of the robots sensors and communication capabilities. A robot within the simulator has the following sensors, communication capabilities and actuators:

* Sense of the neighbors relative position and bearing, where neighbors are robots within line if sight and not further away than 1m.
* Sense for collisions between their own body and other bodies with in the simulation environment. This includes the position on their body where the collision occurred.
* Ability to send and receive directed and broadcast messages to and from their neighbors.
* Ability to control their LED's colors.
* Ability to control the robot's movement.

The features are presented to the user of the simulator using an interface. To gain control over a robot, a robot controller has to be implemented consisting of an initialization and a control loop function. The robot interface is passed as an argument to the control loop where it can be used to implement the robot's behavior. In each step of the simulation, the physics engine is advanced, the neighborhood graph is updated, the communication messages are propagated amongst the robots, robot collisions are computed, the steering vectors of the robots are transformed into physical forces  and the control loops of the robot controllers are executed once. Each of these steps simulates 1/60 of a second.

## Neighborhood
The real R-One robots sense their neighbor's orientation, bearing and distance based on their directed IR communication interfaces. In the simulation this relation is reversed: The IR communications simulation is based on the neighborhood set of a robot. It is faster to send messages within a neighborhood graph that was extracted from the swarm configuration using the physics engine than to simulate the properties of modulated IR lights. In each simulation step the swarm's communication and neighborhood graph is computed based on the distance and line of sight constraints discussed in Section~\ref{sec:preliminaries:model:cgt}. To test for line of sight between any two robots, a virtual ray is cast from one robot to the other. If the ray hits any third object, line of sight is not given. To check the distance constraint for all $n^2$ pairs of robots with complexity less than $O(n^2)$, a rectangular range query selects only a small subset of potentially close robots. The query is posed to a spatial data structure provided by the physics engine at a cost of $O(\log(n))$.
	\begin{figure}[htb]
		\centering
		\includegraphics[width=0.6\textwidth]{./figures/range-query}
		\caption[Range Query]{Some robots might fall into the range query (red square) but are still not in the range of the robot highlighted in blue}
		\label{fig:range_query}
	\end{figure}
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
