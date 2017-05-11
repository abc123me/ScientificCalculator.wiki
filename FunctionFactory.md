# FunctionFactory
The FunctionFactory is a static class made specifically for making functions from pre-made templates
It has the following templates:
- f(x) = ax<sup>2</sup> + bx + c (Quadratic)
- f(x) = sin(ax)b (Sine)
- f(x) = cos(ax)b (Cosine)
- f(x) = mx + b (Line)
- (sin(t)r, cos(t)r) {0 < t < 2pi} (Circle)
- (sin(t)w, cos(t)h) {0 < t < 2pi} (Ellipse)
- More coming  

| Equation                | Code                                                             | Variables
|-------------------------|------------------------------------------------------------------|------------
| a * cos(bx)             | `FunctionFactory.cos(double a, double b)`                        | a - amplitude<br> b - frequency
| a * sin(bx)             | `FunctionFactory.sin(double a, double b)`                        | a - amplitude<br> b - frequency
| ax<sup>2</sup> + bx + c | `FunctionFactory.quadratic(double a, double b, double c)`        | a - Multiplier<br>b - Coefficent<br> c - Constant
| a(x - h)<sup>2</sup> + k| `FunctionFactory.quadratic(Vector2Precise vertex, double a)`     | h - vertex.x <br>k - vertex.y<br>a - Multiplier
| mx + b                  | `FunctionFactory.line(double m, double b)`                       | m - slope<br>b - y intercept
| cos(t)r + x, sin(t)r + y<br>{0 \< t \< 2π}   | `FunctionFactory.circle(Vector2Precise vertex, double r)`      | r - Radius<br>h - vertex.x<br>k - vertex.y
| cos(t)w + x, sin(t)h + y<br>{0 \< t \< 2π}  | `FunctionFactory.ellipse(Vector2Precise vertex, double w, double h)`      | r - Radius<br>h - vertex.x<br>k - vertex.y<br>w - width<br>h - height