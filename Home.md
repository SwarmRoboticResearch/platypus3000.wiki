From simple local behavior much more complex global behavior can emerge. Thus, it is often difficult to predict how even a simple local algorithm behaves at a global level. The most efficient way to test it is then to implement the algorithm and feed it into a simulation. There already exist a bunch of different simulators, but as we did not find any which met our requirements, we designed a new 2D swarm simulator called Platypus3000.

The custom Platypus3000 simulator, written in Java, was specifically developed to simulate robots modeled after the R-Ones. This lack of generality helped to reduce development as well as execution time of the final software because specific features of the R-Ones like directed IR communication could be efficiently implemented in higher abstraction layers instead of the physical layer.

The main features of the Platypus3000 are the following:

* Simulating swarms with up to 3000 robots on a modern computer without getting too slow.
* Simple and fast implementation of robot controllers for rapid prototyping.
* A simple GUI to inspect and manipulate the swarm.
* Tuning parameters during execution.
* Dynamic custom visualization overlays for the local state of a robot.
* Headless execution and creation of vector graphics of the swarm.

We describe the basic simulation in <a href=./Simulation>Simulation</a>, the GUI in Sec.~\ref{sec:sim:gui}, the overlay system in Sec.~\ref{sec:sim:overlay} and the basic programming of robot controller and algorithms in Sec.~\ref{sec:sim:ctrl}.


# Visualization
Since the robots are only simulated in a 2D world, the visualization is two dimensional as well. For this the Processing library\cite{processing} has proven easy to use and fast enough because of its OPENGL \cite{opengl} based backend. Few lines of code provide drawing functions for robots, obstacles and the robots' neighborhood graph. For convenience features like drag n' drop for robots and obstacles, pinning robots to their current position as well as rotation and deleting robots were implemented. The world can be navigated with the mouse using a simple zoom and pan scheme. Screen-shots of the current view can be made using a PDF export feature to obtain a vector graphics representation.

### Parameter Playground
To quickly and intuitively explore the vast parameters space spanned by the many tweaking and tuning possibilities of swarm algorithms, a parameter management system was developed, that requires minimal changes to existing algorithm implementations.

Any float member variable can be registered with its name, its surrounding object (or class for static variables), a group name and a range at the parameter playground. A slider together with its name will automatically be created to control the variables value. Similarly, boolean variables can be attached to labeled checkboxes to control their state. This works purely based on Javas reflection and introspection features.
\begin{figure}
	\centering
	\includegraphics[width=\textwidth]{./figures/gui}
	\caption[Parameter Playground(GUI)]{The \ac{GUI} with the parameter-playground on the left and the overlay management on the right. Please notice that it only contains so many entries because the controller is very complex.}
	\label{fig:gui}
\end{figure}

## Overlays
It is not only difficult to infer global behavior out of local behavior but also the reverse direction can be challenging. Therefor a tool to visualize the internal states of the individual robots, which cause the global behavior of the swarm, is a necessary addition to the classical debugger.

The overlay system allows a look not only into a single robots states but gives an overview over the whole swarm to quickly identify errors, that can barely be found with a normal debugger. The main idea is to dynamically visualize the state of the swarm robots, e.g. by drawing different forces as arrows on top of the robots or by colorizing the robots to symbolize different states.

A simple GUI (see Fig.~\ref{fig:gui}) allows the configuration of those overlays.
In the GUI the overlays can be individually activated for all robots or only the select robots and the colors can be changed. The colors are either picket automatically from a predefined palette (The schemes on [http://colorbrewer2.org/](http://colorbrewer2.org/) by Cynthia Brewer proved to be very helpful.) or are assigned manually in the robot controllers. Most of the figures in this thesis were created by activating an appropriate set of overlays and printing the visualization to a file.
