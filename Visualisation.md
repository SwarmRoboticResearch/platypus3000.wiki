# Visualization
Since the robots are only simulated in a 2D world, the visualization is two dimensional as well. For this the Processing library <a href="https://processing.org/">processing</a> has proven easy to use and fast enough because of its <a href="https://www.opengl.org/">OPENGL</a> based backend. Few lines of code provide drawing functions for robots, obstacles and the robots' neighborhood graph. For convenience features like drag n' drop for robots and obstacles, pinning robots to their current position as well as rotation and deleting robots were implemented. The world can be navigated with the mouse using a simple zoom and pan scheme. Screen-shots of the current view can be made using a PDF export feature to obtain a vector graphics representation.

### Parameter Playground
To quickly and intuitively explore the vast parameters space spanned by the many tweaking and tuning possibilities of swarm algorithms, a parameter management system was developed, that requires minimal changes to existing algorithm implementations.

Any float member variable can be registered with its name, its surrounding object (or class for static variables), a group name and a range at the parameter playground. A slider together with its name will automatically be created to control the variables value. Similarly, boolean variables can be attached to labeled checkboxes to control their state. This works purely based on Javas reflection and introspection features.
<p>
<img src="./figures/gui.png" alt="GUI Image" >
</br>
Figure 1: The GUI with the parameter-playground on the left and the overlay management on the right. Please notice that it only contains so many entries because the controller is very complex.
</p>




