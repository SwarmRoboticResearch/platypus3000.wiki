From simple local behavior much more complex global behavior can emerge. Thus, it is often difficult to predict how even a simple local algorithm behaves at a global level. The most efficient way to test it is then to implement the algorithm and feed it into a simulation. There already exist a bunch of different simulators, but as we did not find any which met our requirements, we designed a new 2D swarm simulator called Platypus3000.

The custom Platypus3000 simulator, written in Java, was specifically developed to simulate robots modeled after the R-Ones. This lack of generality helped to reduce development as well as execution time of the final software because specific features of the R-Ones like directed IR communication could be efficiently implemented in higher abstraction layers instead of the physical layer.
However, this simulator should be appropriated for nearly all circle shaped robots that do not have any uncommon features.
To test algorithms under different conditions, the simulator has become more and more generic in some parameters.
These parameters are still very limited but should match the common assumptions in theoretical research.
We do not intend to give you much more specialisation possibilities as the simulator should stay simple.

The main features of the Platypus3000 are the following:

* Simulating swarms with up to 3000 robots on a modern computer without getting too slow.
* Simple and fast implementation of robot controllers for rapid prototyping.
* A simple GUI to inspect and manipulate the swarm.
* Tuning parameters during execution.
* Dynamic custom visualization overlays for the local state of a robot.
* Headless execution and creation of vector graphics of the swarm.

We describe the basic simulation in <a href=./Simulation>Simulation</a>, the GUI in <a href=./Visualisation>Visualisation</a>, the overlay system in <a href=./Overlays>Overlays</a> and the basic programming of robot controller and algorithms in <a href=./Robot-Programming>Robot Programming</a>.

<p>
<img src="https://github.com/SwarmRoboticResearch/platypus3000/wiki/figures/Platypus3000-Screenshot.png" alt="Simulator Screenshot">
A screenshot of the simulator
</p>
