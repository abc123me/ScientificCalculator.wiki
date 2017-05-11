# Demos
## Basic usage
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
![Result](https://github.com/abc123me/ScientificCalculator/blob/master/demos/basic-usage-result-1.png?raw=true)  
Let's move it down some  
`p.position.y -= 0.5d;`  
After we move it, we need to update the CoordinatePlane  
`cp.recalculate();`  
Here's our result (via. `cp.takeScreenshot()`):  
![Result](https://github.com/abc123me/ScientificCalculator/blob/master/demos/basic-usage-result-2.png?raw=true)  

## Functions
First, We will create our CoordinatePlane 
`CoordinatePlane cp = PlaneFactory.makePlaneWindow2D();`
