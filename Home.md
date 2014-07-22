The Platypus3000 is a java swarm simulation with especially regard of ease to program and analyse.
It uses JBox2d as physic unit and Processing for visualisation.
The source is split into three parts: The simulation, the visualisation and the analytics tools.
The simulation is independent of the others and if you want to run it headless you can use this part alone.
However a simulation without output is quite useless, therefore the part visualisation can visualise the state of the swarm and you can even manipulate it with the GUI. The visualisation is orientated on the classic representation of robots as a cycle with a line giving the direction. The visualisation can also print to PDF (vector graphic) which is very useful for creating figures for papers. The analytics tools are for custom visualisations, for example visualising the state of a robot or the direction of some force. 

* Simulation
* Visualisation
* [Analytics Tools](https://github.com/SwarmRoboticResearch/platypus3000/wiki/Analytics-Tools)