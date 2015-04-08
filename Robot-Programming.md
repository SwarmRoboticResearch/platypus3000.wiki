# Robot Programming
There are two main points we found to be important when implementing elegant robot controllers:
	1. A controller must be easy and familiar to write.
	2. Algorithms must be reusable and easy to combine.
For the first point we decided to orientate the robot controller style on the <em>init</em>/<em>loop</em>-style of Processing.
The implementation is done by extending an abstract class which requires the implementation of the <em>init()</em> and the <em>loop()</em> methods.
Both methods have a <em>robot interface</em> as parameter to control the robot and access the sensor values.

Algorithms are implemented similarly but as an algorithm may depend on others or shall be combined with others, an <em>algorithm manager</em> and a <em>force tuner</em> have been introduced.
While the <em>algorithm manager</em> cares for the correct order of execution of the algorithms, the <em>force tuner</em> allows algorithms, which return a velocity, to be activated and weighted dynamically during the execution via a simple GUI.

## Robot Controller
To implement a robot controller, the abstract class <em>RobotController</em> has to be extended.
It has the method <em>void init(RobotInterface robot)</em> which is called once in the beginning, and <em>void loop(RobotInterface robot)</em>, which is called in every simulation step.
The simulation can only proceed if all controllers finished their work, thus robot controllers have to be implemented to finish within one time step and save their values needed for the next time step.
Continuously running algorithms are not possible.
A robot controller which does nothing at all looks as follows:
<pre>
import platypus3000.simulation.\*;

public class DumbController extends RobotController {

  @Override
  public void init(RobotInterface robot) {
    //Setup controller
  }

  @Override
  public void loop(RobotInterface robot) {
    //Read sensors and adjust movement
  }
}
</pre>

Even if the robot interface is passed as an argument, it always stays the same for each controller.
Thus, every robot in the simulation has its own instance of the robot controller.
Nonetheless, it is possible to replace the controller of a robot during the execution of the simulation.
This is for example used to implement a manual controller via the mouse in the interactive visualization, which is swapped in for selected controllers.

The robot interface provides the following methods:
	- <em>int getID()</em> Returns the unique id of the robot.
	- <em>void send(MessagePayload message, int address)</em> Sends a message to a specific neighbor.
	- <em>void send(MessagePayload msg)</em> Sends a message to all neighbors.
    - <em>Iterable<Message> incomingMessages()</em> Returns an iterator over all received messages.
	- <em>LocalNeighborhood getNeighborhood()</em> Returns the neighborhood.
	- <em>boolean hasCollision()</em> True if the robot is colliding with something.
	- <em>float getCollisionSensor()</em> The bearing of the collision.
	- <em>Vec2 getLocalPositionOfCollision()</em> The local position of the collision.
	- <em>void setSpeed(float speed)</em> Sets the velocity into the direction of the robot's orientation.
	- <em>void setRotation(float rotation)</em> Sets the angular velocity.
	- <em>void setMovement(Vec2 direction)</em> Sets a 2D-Velocity vector which is automatically transformed into speed and rotation.
	- <em>Vec2 getLocalMovement()</em> Returns the actual local 2D-Velocity.
	- <em>void say(String text)</em> Prints a text below the robot in the Visualisation.
	- <em>long getLocalTime()</em> An increasing local time.

## Algorithms
When an algorithm should be reused, its implementation as a robot controller is not useful.
Inheritance may allow some kind of reuse but as Java does not allow multi-inheritance, combining different algorithms is difficult.
Therefore, algorithms are implemented separately and managed by an <em>algorithm manager</em> which executes them in the right order.
If a controller wants to use an algorithm, it creates an instance of it in the init-phase and adds it to an algorithm manager.
The algorithm manager loops all algorithms in the beginning of the loop-method to update their results.
A controller using the flocking algorithm and the boundary algorithm can look as follows:


<pre>
public class FlockingAndBoundaryController extends RobotController {
  AlgorithmManager algorithmManager = new AlgorithmManager();

  OlfatiSaber_Alg1 flockingAlgorithm;
  StateManager stateAlgorithm; //Exposed Variables needed for boundary
  BoundaryDetection boundaryAlgorithm;

  @Override
  public void init(RobotInterface robot) {
    flockingAlgorithm = new OlfatiSaber_Alg1(this);
    algorithmManager.addLoopAlgorithm(flockingAlgorithm);
    stateAlgorithm = new StateManager();
    algorithmManager.addLoopAlgorithm(stateAlgorithm);
    boundaryAlgorithm = new BoundaryDetection(this, stateAlgorithm);
    algorithmManager.addLoopAlgorithm(boundaryAlgorithm);
  }

  @Override
  public void loop(RobotInterface robot) {
   algorithmManager.loop(robot);
   robot.setMovement(flockingAlgorithm.getForce().add(
      boundaryAlgorithm.getBoundaryForce()));
  }
}
</pre>


Algorithms for the controller implement the interface <em>Loopable</em> which has the methods <em>Loopable[] getDependencies()</em> and <em>void loop(RobotInterface robot)</em>.
The method <em>getDependencies</em> returns those algorithms which have to be executed before and the method <em>loop</em> executes the actual algorithm.
The <em>algorithm manager</em> then automatically executes all algorithms in the right order (Circular dependencies are resolved using a special time-travel technique that we can not elaborate any further at this point because of concerns about the national security.).

Integrating multiple algorithms which produce forces like the flocking algorithm, is often a matter of tuning the influence of each force.
For this reason we developed a force tuner which allows dynamic activation and weighting of those forces via a GUI (Figure 1).
It also shows the current influences of different forces acting on the selected robot.
The forces are differed by a name given as a string.
As we mostly want to tune the algorithms of not only a single but a group of robots, the weightings are for groups of robots.
The GUI switches between different groups via a <em>JComboBox</em> at the top of the window.

<p>
<img src="./figures/forcetuner.png" alt="forcetuner.png">

Figure 1: The GUI of the force tuner. In the first column the force can be activated or removed. The name of the force is shown in the second column. In the third column the influence can be changed and the fourth column shows the strength of the force at the selected robot.
</p>



## Configurations
To simulate a swarm we do not only need a robot controller but also the initial positions of the robots.
We call this a configuration.
First a simulator object has to be created.
Afterwards we can create robots by passing them a controller, the simulator object, and an initial pose.
%If you want to have many robots, you may wish to do this by a loop with random positions.
Finally, we can either execute single simulation steps manually or start it within an interactive visualization.
For simple controller and a swarm of only three robots the initialization could look like this.
<pre>
Simulator sim = new Simulator();
Robot r1 = sim.createRobot(1, 2, 0); r1.setController(new OwnController());
Robot r2 = sim.createRobot(1.2f, 2, 0); r2.setController(new OwnController());
Robot r3 = sim.createRobot(1.4f, 2, 0); r3.setController(new OwnController());
new VisualisationWindow(sim);
</pre>
