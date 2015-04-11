We are working in an arbitrary code block, e.g. the main function.

1. Create a simulation environment
-------------------------------------
First you need to create a simulation environment by 
<pre>Simulator sim = new Simulator();</pre>
This creates a simulation with the basic configuration properties (robot size/range/maximal speed, etc.).
If you want to use a modified configuration, copy the platypus3000/simulation.properties and change the values.
The file is commented so you should have no problems. 
Then you must tell the simulator to initialize with a different file by creating it with
<pre>Simulator sim = new Simulator(new Configuration("YOUR_PROPERTIES_PATH"));</pre>
With 
<pre>new VisualisationWindow(sim);</pre>
you can open a visualisation of the simulator. Because you haven't any robot yet, this will be quite boring.

2. Create a robot
-------------------------------------
When you now have a simulator environment you can create robots in it by
<pre>Robot ourNewRobot = sim.createRobot(x,y,orientation)</pre>
where <i>x,y</i> (float) are the global coordinates in meter the robot is placed at and <i>orientation</i> (float) is the orientation in radian the robot has.
If you want, you can also give the robot a name and/or and specific id as additional parameters. If these parameters are omited, the simulator will do this for you. The id has of course to be unique, otherwise an exception is thrown.
If you now open the visualisation, you will be able to see the robots. If you click on them, you can steer the selected robot by pressing the right mouse button.

3. Control a robot
-------------------------------------
You are now able to create some robots, but they are not able to do anything on their own.
We are now gonna change this.
Robots are controlled by <i>RobotController</i> objects.
Let's create a simple one where the robot simply moves in circles.
<pre>Simulator sim = new Simulator();
Robot r = sim.createRobot(0,0,0);
r.setController(new RobotController() {
            @Override
            public void loop(RobotInterface robot) {
                robot.setMovement(new Vec2(1,1)); //Use (1,1) as movement
            }
        });
new VisualisationWindow(sim);
</pre>
As can bee seen, the <i>RobotController</i> controlls a robot by the <i>RobotInterface</i> that provides functions for input and output.
There are many other methods, e.g. with robot.sendMessage(...) you can send messages.
Take a look at <i>platypus3000/src/main/java/platypus3000/simulation/control/RobotInterface.java</i> for more details.


