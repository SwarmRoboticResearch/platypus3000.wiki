Local Overlays are used for custom visualisation on robot level. For example for showing the state of the robot. They can be used for drawing onto the foreground or background of the visualation and coloring the robots. The user is able to activate or deactivate them in the GUI so better make to much then to less overlays. The main purpose of them is to validate how swarm algorithms emerge on global level. This is often very hard to predict and so this is one of the features of this simulator. We were not sufficated with the possiblities of other simulators (but we didn't searched that long, since we were able to create a first running version within one day.). As many overlays have to be distinguishable, we also provide a color manager, which gives you dynamic changeable colors, so that you don't have to worry for that.

Programming
--------------

The programming of overlays is very easy. You can put your overlay into the package 'platypus3000.analyticstools.overlays', where already some preimplemented ones are. 

1. Create a subclass of LocalOverlay.java (Platypus3000/src/main/java/platypus3000/analyticstools/LocalOverlay.java)

1. Fetch the colors you want to use in the constructor

1. Implement the methods drawBackground(PGraphics pGraphics, ColorInterface robot) and drawForeground(PGraphics pGraphicsForeground)

<pre>
public class UselessOverlay extends LocalOverlay {
    DynamicColor ourDynamicColor;

    public VectorOverlay(RobotController controller, String name) {
        super(controller, name);
        ourDynamicColor = getColor("Our Color")
    }

    public VectorOverlay(RobotController controller, String name, Vec2 drawnVector){
        super(controller, name);
        this.drawnVector = drawnVector;
        this.color = getColor(name);
    }

    //Draws something onto the background or adds/sets the color of the robot
    @Override
    public void drawBackground(PGraphics pGraphicsBackground, ColorInterface robot) {
        robot.addColor(ourDynamicColor.getColor()); //Color the robot. This can only be done in this method.
    }

    //Draws something onto the foreground. Cannot set color of the robot
    @Override
    protected void drawForeground(PGraphics pGraphics) {
       //Use PGraphics to draw something. Take a look at processing (there are a lot of tutorials and its very easy)
       pGrahics.fill(ourDynamicColor.getColor()); //Set the drawing color
       pGraphics.line(0, 0, 1, 0); //A line pointing into the front of the robot
       //The coordinate system is transformed to the viewpoint of the robot.
       //(0,0) is the middlepoint of the robot and (1,0) one meter in front of its nose.
    }
}
</pre>