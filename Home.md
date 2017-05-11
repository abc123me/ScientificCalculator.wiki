# Welcome to the ScientificCalculator wiki!
## Graphing
### The CoordinatePlane
Graphing is done via the CoordinatePlane contained in the package `net.net16.jeremiahlowe.scicalc.cartesian_plane`, this package has all the resources needed for a 2D coordinate plane which can easily graph functions in points.
<br>
The CoordinatePlane extends JComponent, so it can be simply added to an existing GUI, Unlike [jzy3d](http://www.jzy3d.org/) which is inconvient to use and needs [JOGL](https://jogamp.org/jogl/www/) to work this can easily be created using only `javax.swing.JFrame`, and this library (Of course)!
<br>
``` Java
CoordinatePlane cp = new CoordinatePlane();
JFrame j = new JFrame();
j.add(cp);
j.setBounds(100, 100, 300, 300);
j.setVisible(true);
```
### Functions
Functions are the method for actually drawing (there are two others) to the plane
<br>
They can be added by the following:
``` Java
cp.addFunction(UnaryFunction/BinaryFunction/PolarFunction f);
```
### Points