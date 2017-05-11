# The order of graphics
There are various Graphical items that are drawn with the CoordinatePlane they are as follows:
1. PaintHandlers.prePaint()
2. Background grid
3. Points
4. Function manager
   1. UnaryFunctions
   2. BinaryFunctions
5. PaintHandlers.paint()
6. Axes lines and arrows
7. Axes tick marks and labels
8. PaintHandlers.postPaint()
# PlanePaintHandler
The PlanePaintHandler is an interface that is used to register custom painting onto the CoordinatePlane, this is very useful if you would like to add text or draw figures on the plane  
Here are some practical examples:
- Plot your minecraft health over time
- Plot voltage output from a solar array over time
- Make cool animations
- Play tic-tac-toe
- Add a background image
- Whatever you want
To use the PlanePaintHandler is very simple:
``` Java
CoordinatePlane cp = PlaneFactory.makePlaneWindow2D();
    cp.addPaintHandler(new PlanePaintHandler() {
    @Override
    public void prePaint(Graphics g) {
	g.setColor(Color.BLACK);
	int so = cp.getSurroundingOffset();
	g.setFont(new Font("Comic Sans MS", Font.PLAIN, 24)); 
	g.drawString("Hello github!", so, g.getFontMetrics().getHeight() + so);
    }
    @Override public void paint(Graphics g) {}
    @Override public void postPaint(Graphics g) {}
});
cp.takeScreenshot("demos/github-logo-paint-handler.png", "png");
```
Results in:  
![Result image](https://raw.githubusercontent.com/abc123me/ScientificCalculator/master/demos/github-logo-paint-handler.png)