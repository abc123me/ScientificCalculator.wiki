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
	int width = cp.getWidth(), height = cp.getHeight();
	g.setColor(Color.YELLOW);
	g.drawRect(0, 0, width, height);
	try {
	    URL url = new URL("https://assets-cdn.github.com/images/modules/logos_page/GitHub-Mark.png");
	    g.drawImage(Toolkit.getDefaultToolkit().getImage(url), 0, 0, cp.getWidth(), cp.getHeight(), null);
	    cp.recalculate();
            cp.takeScreenshot("demos/github-logo-paint-handler.png", "png");
	} catch (MalformedURLException e) {
	    e.printStackTrace();
	}
    }
    @Override public void paint(Graphics g) {}
    @Override public void postPaint(Graphics g) {}
});
```