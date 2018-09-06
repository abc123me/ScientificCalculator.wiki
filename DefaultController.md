# DefaultController
The DefaultController is a class used for controlling the offset, size, and miscellaneous variables of the CoordinatePlane, the DefaultController has two constructors as seen here:
```java
public DefaultController(CoordinatePlane);
public DefaultController(CoordinatePlane, boolean);
```
The DefaultController class implements the MouseWheelListener (for zoom), MouseMotionListener (for dragging), and the KeyListener (for listening to keypresses). If using the first constructor the 3 listeners are all added to the CoordinatePlane class provided, however if the second parameter is false then it wouldn't be added. This is useful since you may want to implement a GUI with a zoom slider, instead of a mouse wheel zooming system, this can be done by the following methods:
```java
public void zoom(int xp, int yp, boolean forced);
public void zoom(int xp, int yp);
public void animateToggle();
public void setTickAmount(int x, int y);
```
It also has default keybinds as seen here:
```java
public int toogleLabelsKey = KeyEvent.VK_E; //Toggles labels
public int zoomIn = KeyEvent.VK_W; //Zooms in
public int zoomOut = KeyEvent.VK_S; //Zooms out
public int zoomInH = KeyEvent.VK_LEFT; //Zoom in on X axis
public int zoomOutH = KeyEvent.VK_RIGHT; //Zoom out on X axis
public int zoomInV = KeyEvent.VK_UP; //Zoom in on Y axis
public int zoomOutV = KeyEvent.VK_DOWN; //Zoom out on Y axis
public int panUp = KeyEvent.VK_I; //Pans up
public int panDown = KeyEvent.VK_K; //Pans down
public int panLeft = KeyEvent.VK_J; //Pans left
public int panRight = KeyEvent.VK_L; //Pans right
public int redraw = KeyEvent.VK_SPACE; //Redraws the plane
public int animateToggle = KeyEvent.VK_P; //Toggles animation
public int escapeKey = KeyEvent.VK_ESCAPE; //Calls System.exit(0);
```
For animation it uses a separate animator thread for animation, but it's kinda crappy so if I were you I would implement my own animation.

In terms of mouse control, the scroll wheel can be used to zoom in/out and the mouse can be dragged to move around the plane.