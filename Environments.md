The simulator is able to use line environements. A robot is not able to pass a line of such an environment.
The environment can either be loaded from a file by
<pre>Simulator sim = new Simulator(...);
sim.environment.buildFromFile("EnvFile");
</pre>
where such a file may look like 
<pre>#Comment

#Blank lines are ok, too
#first lines
(0.5,1),(2,1),(1,1)
#second line (simple). Spaces are ignored
(3,0.12),   (5,  1)</pre>

Otherwise, lines can also be defined by
<pre>sim.environment.addLines(new Vec2(1,0),new Vec2(1,1),new Vec2(2,1));</pre>