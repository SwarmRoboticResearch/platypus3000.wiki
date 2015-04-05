# Visualization
Since the robots are only simulated in a 2D world, the visualization is two dimensional as well. For this the Processing library <a href="https://processing.org/">processing</a> has proven easy to use and fast enough because of its <a href="https://www.opengl.org/">OPENGL</a> based backend. Few lines of code provide drawing functions for robots, obstacles and the robots' neighborhood graph. For convenience features like drag n' drop for robots and obstacles, pinning robots to their current position as well as rotation and deleting robots were implemented. The world can be navigated with the mouse using a simple zoom and pan scheme. Screen-shots of the current view can be made using a PDF export feature to obtain a vector graphics representation.

### Parameter Playground
To quickly and intuitively explore the vast parameters space spanned by the many tweaking and tuning possibilities of swarm algorithms, a parameter management system was developed, that requires minimal changes to existing algorithm implementations.

Any float member variable can be registered with its name, its surrounding object (or class for static variables), a group name and a range at the parameter playground. A slider together with its name will automatically be created to control the variables value. Similarly, boolean variables can be attached to labeled checkboxes to control their state. This works purely based on Javas reflection and introspection features.
<p>
<img src="./figures/gui.png" alt="GUI Image" width="500">
</br>
Figure 1: The GUI with the parameter-playground on the left and the overlay management on the right. Please notice that it only contains so many entries because the controller is very complex.
</p>

## Overlays
It is not only difficult to infer global behavior out of local behavior but also the reverse direction can be challenging. Therefor a tool to visualize the internal states of the individual robots, which cause the global behavior of the swarm, is a necessary addition to the classical debugger.

The overlay system allows a look not only into a single robots states but gives an overview over the whole swarm to quickly identify errors, that can barely be found with a normal debugger. The main idea is to dynamically visualize the state of the swarm robots, e.g. by drawing different forces as arrows on top of the robots or by colorizing the robots to symbolize different states.

A simple GUI (see Fig.~\ref{fig:gui}) allows the configuration of those overlays.
In the GUI the overlays can be individually activated for all robots or only the select robots and the colors can be changed. The colors are either picket automatically from a predefined palette (The schemes on <a href="http://colorbrewer2.org/">http://colorbrewer2.org/</a> by Cynthia Brewer proved to be very helpful.) or are assigned manually in the robot controllers. Most of the figures in this thesis were created by activating an appropriate set of overlays and printing the visualization to a file.
