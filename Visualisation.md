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

A simple GUI (see Figure 1) allows the configuration of those overlays.
In the GUI the overlays can be individually activated for all robots or only the select robots and the colors can be changed. The colors are either picket automatically from a predefined palette (The schemes on <a href="http://colorbrewer2.org/">http://colorbrewer2.org/</a> by Cynthia Brewer proved to be very helpful.) or are assigned manually in the robot controllers. Most of the figures in this thesis were created by activating an appropriate set of overlays and printing the visualization to a file.

<p>
<img src="./figures/discretecoloroverlay.png" alt="discretecoloroverlay.png" width = "200">
</br>

Figure 2a: Discrete color overlay
</p>
<p>
<img src="./figures/fadingcoloroverlay.png" alt="fadingcoloroverlay.png" width="200">

Figure 2b: Fading color overlay
</p>
<p>
<img src="./figures/vectoroverlay.png" alt="vectoroverlay.png" width = "200">

Figure 2c: Vector overlay
</p>
<p>
<img src="./figures/multivectoroverlay.png" alt="multivectoroverlay.png" width = "200">

Figure 2d: Multi vector overlay
</p>
<p>
<img src="./figures/multiring.png" alt = "multiring.png" width="50">
Figure 2e: If multiple color overlays are active, they are split into rings
</p>

There is already a set of generic overlays to visualize vectors, float values and discrete states.
The <em>vector overlay</em>, which can be seen in Figure 2c, visualizes a vector by an arrow.
It is also possible to visualize a set of vectors with the <em>multi vector overlay</em>, shown in Figure 2d.
To visualize a float value within a specified range, like the density, the <em>fading color overlay</em> can be used (Figure 2b).
It fades between two robot colors for an upper and a lower bound.
If only discrete states, like the boundary state, have to be visualized, the <em>discrete color overlay</em>, which is shown in Figure 2a is a valid choice.
For a finite set of states, it colors the robots in a specific color, depending on the state.
If there are different overlays active which color the robots, each overlay only colors a ring of the robot, as shown in Figure 2e.

Own overlays can be implemented by extending the abstract <em>LocalOverlay</em> class.
It requires the implementation of a foreground and a background drawing loop, which can be left empty if not needed.
The coordinate system is local as described in Sec.~\ref{sec:preliminaries:model:vm}.
A simple overlay which tracks a vector and visualizes it by a line can be implemented as follows:

<pre>
public class VectorAsLineOverlay extends LocalOverlay {
  public Vec2 drawnVector;
  DynamicColor color;

  public VectorOverlay(RobotController controller, String name, Vec2 vector) {
    super(controller, name);
    this.drawnVector = vector;
    this.color = getColor(name); //obtain the color from a palette
  }

  @Override
  public void drawBackground(PGraphics pGraphics, ColorInterface robot) {
    //Nothing to do
  }

  @Override
  protected void drawForeground(PGraphics pGraphics) {
    if(drawnVector != null && drawnVector.lengthSquared() &gt 0) { //check vector
      pGraphics.stroke(color.getColor()); //set stroke color
      pGraphics.line(0,0, drawnVector.x, drawnVector.y); //draw line
    }
  }
}
</pre>

Overlays for a robot are efficiently managed with a hash map and only executed if they are active.

There are not only robot specific overlays but also global overlays, with access to all robots.
They can for example be used to calculate and visualize global metrics or algorithms.
<p>
	<img src="./figures/simulatorwindows.png" alt = "simulatorwindows.png">
	Figure 3: The visualization and the other elements are each executed in a separate window.
</p>



