# Demos
## Basic usage
Making a coordinate plane, with window:  
`CoordinatePlane cp = PlaneFactory.makePlaneWindow2D();`
### PlaneFactory factories
``` Java
makePlaneWindow2D(String title)
makePlaneWindow2D(boolean fullscreen)
makePlaneWindow2D(int width, int height)
makePlaneWindow2D(String title, boolean fullscreen)
makePlaneWindow2D(String title, int width, int height)
makePlaneWindow2D(String title, boolean fullscreen, int width, int height)
```
## Points
Let's start by making a coordinate plane using the PlaneFactory, so we don't have to create a JFrame and configure everything.  
`CoordinatePlane cp = PlaneFactory.makePlaneWindow2D();`  
Now, that we have a CoordinatePlane, lets add a point!  
`Point p = new Point(new Vector2Precise(1, 1));`  
Lets give it some fancy styling  
``` Java
p.setColor(Color.BLUE);
p.style = PointStyle.Square;
p.fLabel.label = "Our point!";
```  
Now to add the point  
`cp.addPoint(p);`  
Heres the result (via. `cp.takeScreenshot()`):  
![Result](https://github.com/abc123me/ScientificCalculator/blob/master/demos/images/functions-and-points-1.png?raw=true)  
Let's move it down some  
`p.position.y -= 0.5d;`  
After we move it, we need to update the CoordinatePlane  
`cp.recalculate();`  
Here's our result (via. `cp.takeScreenshot()`):  
![Result](https://github.com/abc123me/ScientificCalculator/blob/master/demos/images/functions-and-points-2.png?raw=true)  

## Functions
Please refer to the [Points demo](#points), we will be using the code from it
First off, lets make a class for our Parabola function:
``` Java
class Parabola extends UnaryFunction{
	public double h = 0, k = 0;
	@Override
	public double f(double x) {
		return Math.pow(x - h, 2) + k;
	}
}
```
Now, we will add it to the CoordinatePlane
``` Java
Parabola para = new Parabola();
cp.addFunction(para);
cp.recalculate();
cp.takeScreenshot("demos/images/functions-and-points-3.png", "png");
```
![Result](https://github.com/abc123me/ScientificCalculator/blob/master/demos/images/functions-and-points-3.png?raw=true)  
So, now we have a parabola, cool in all, but we can re-position it, and rename it.  
``` Java
para.h = p.position.x;
para.k = p.position.y;
p.fLabel.label = "A parabola!";
cp.recalculate();
cp.takeScreenshot("demos/images/functions-and-points-4.png", "png");
```
![Result](https://github.com/abc123me/ScientificCalculator/blob/master/demos/images/functions-and-points-4.png?raw=true)  
And we will also add in a circle using the FunctionFactory
``` Java
BinaryFunction pf = FunctionFactory.circle(p.position, 2);
cp.addFunction(pf);
cp.recalculate();
cp.takeScreenshot("demos/images/functions-and-points-5.png", "png");
```
![Result](https://github.com/abc123me/ScientificCalculator/blob/master/demos/images/functions-and-points-5.png?raw=true)
# Code
## Functions and points
``` Java
import java.awt.Color;

import net.net16.jeremiahlowe.scicalc.Enums.PointStyle;
import net.net16.jeremiahlowe.scicalc.cartesian_plane.CoordinatePlane;
import net.net16.jeremiahlowe.scicalc.cartesian_plane.PlaneFactory;
import net.net16.jeremiahlowe.scicalc.cartesian_plane.Point;
import net.net16.jeremiahlowe.scicalc.functions.FunctionFactory;
import net.net16.jeremiahlowe.scicalc.functions.std.BinaryFunction;
import net.net16.jeremiahlowe.scicalc.functions.std.UnaryFunction;
import net.net16.jeremiahlowe.scicalc.utility.collections.Vector2Precise;

public class PointsAndFunctions {
	public static void main(String[] args) throws Exception{
		CoordinatePlane cp = PlaneFactory.makePlaneWindow2D(); //Make the plane
		Point p = new Point(new Vector2Precise(1, 1)); //Create the point
		p.setColor(Color.BLUE);
		p.style = PointStyle.Square;
		p.fLabel.label = "Our point!";
		cp.addPoint(p); //Add the point 
		cp.takeScreenshot("demos/images/functions-and-points-1.png", "png");
		p.position.y -= 0.5d; //Reposition it
		cp.recalculate(); //Redraw the plane
		cp.takeScreenshot("demos/images/functions-and-points-2.png", "png");
		Parabola para = new Parabola();
		cp.addFunction(para);
		cp.recalculate();
		cp.takeScreenshot("demos/images/functions-and-points-3.png", "png");
		para.h = p.position.x;
		para.k = p.position.y;
		p.fLabel.label = "A parabola!";
		cp.recalculate();
		cp.takeScreenshot("demos/images/functions-and-points-4.png", "png");
		BinaryFunction pf = FunctionFactory.circle(p.position, 2);
		cp.addFunction(pf);
		cp.recalculate();
		cp.takeScreenshot("demos/images/functions-and-points-5.png", "png");
	}
}
class Parabola extends UnaryFunction{
	public double h = 0, k = 0;
	@Override
	public double f(double x) {
		return Math.pow(x - h, 2) + k;
	}
}
```  