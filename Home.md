# Welcome to the ScientificCalculator wiki!
## CoordinatePlane
Graphing is done via the CoordinatePlane contained in the package `net.net16.jeremiahlowe.scicalc.cartesian_plane`, this package has all the resources needed for a 2D coordinate plane which can easily graph functions in points.  

The CoordinatePlane extends JComponent, so it can be simply added to an existing GUI, Unlike [jzy3d](http://www.jzy3d.org/) which is inconvient to use and needs [JOGL](https://jogamp.org/jogl/www/) to work this can easily be created using only `javax.swing.JFrame`, and this library (Of course)!  

``` Java
CoordinatePlane cp = new CoordinatePlane();
JFrame j = new JFrame();
j.add(cp);
j.setBounds(100, 100, 300, 300);
j.setVisible(true);
```
### Modifying the plane:
- To resize the viewport use the method `setViewortSize(double width, double height)`
- To redraw/repaint use the method 'recalculate()' not 'repaint()'
- To modify the axes, use the following methods:
  - Ticks are the small mark on the axes
  - 'setTickColor(Color c)' Sets the axes tick color
### Notes:
- It is recomended to call the `recalculate()` method **instead** of the `repaint()` method, Upon need of repaint/redraw.
- The CoordinatePlane does not rely upon any external libraries
- It does NOT use normal pixel positioning it draws in world coordinates, Ex: (0, 0) would not be the top-left corner of the plane, by default, it is the center of the plane

## Functions
Functions are the method for actually drawing (there are two others) to the plane  
They can be added by the following methods this directly makes a call to the internal call FunctionManager which draws and deals with functions, then calls the recalculate() method  
``` Java
// cp is an instance of CoordinatePlane
cp.addFunction(UnaryFunction f);
cp.addFunction(BinaryFunction f);
```
## Function hiearchy
There are two main types of functions
- FunctionDrawParameters
  - UnaryFunction
    - PointSlopeLine
  - BinaryFunction
    - PolarFunction

## UnaryFunction
The UnaryFunction is a normal function as you have probably seen in high school, Really basic and simple, Here are some examples with their Java counterparts:
- Quadratic (y = x<sup>2</sup> - 1)  
  ``` Java
  UnaryFunction quad = new UnaryFunction(){
      public double f(double x){
          return Math.pow(x, 2) - 1;
      }
  }
  ```
  Or via the FunctionFactory we can just do:  
  `UnaryFunction quad = FunctionFactory.quadratic(1, 0, -1);`
- Let's make it graph on the x-axis! 'quad.drawOnX = true;`
  
  
  