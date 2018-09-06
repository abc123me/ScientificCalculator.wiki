# Functions
Functions are the method for actually drawing (there are two others) to the plane  
They can be added by the following methods this directly makes a call to the internal call FunctionManager which draws and deals with functions, then calls the recalculate() method  
The default constructor for all functions is:  
`new <Function>();`
``` Java
// cp is an instance of CoordinatePlane
cp.addFunction(UnaryFunction f);
cp.addFunction(BinaryFunction f);
// in the future it will become
cp.add(Object o);
```
## Function types  
There are four main types of functions
- [UnaryFunction](#unaryfunction) (extends FunctionDrawParameters)
- [PointSlopeLine](#pointslopeline) (extends UnaryFunction)
- [BinaryFunction](#binaryfunction) (extends FunctionDrawParameters)
- [PolarFunction](#polarfunction) (extends BinaryFunction)

## UnaryFunction
The UnaryFunction is a normal function as you have probably seen in high school, there is one changing variable and one output variable, Really basic and simple, Here are some examples with their Java counterparts:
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
- Let's make it graph on the x-axis! `quad.drawOnX = true;`
- The hasLimits field should be ignored, it attempts to not draw the line on plane's border

## BinaryFunction
The BinaryFunction is a function in which there is one changing variable and 2 output variables (x and y),the range of these variables, by default, is '0 to 2π', but can be changed by overriding the methods `double getThetaMin()` and `double getThetaMax()`, this type of function has a custom increment, normally the increment is calculated by `return (getThetaMax() - getThetaMin()) / 100d;`, These will allow circles, etc.
- Circle (x = cos t, y = sin t where {0 < t < 2π})
  ``` Java
  BinaryFunction circle = new BinaryFunction(){
     public double Xt(double t){
        return Math.cos(t);
     }
     public double Yt(double t){
        return Math.sin(t);
     }
  }
  ```
Recently I fixed a bug, so now you can set the point amount by overriding the `int getPointAmount()` function or override the increment with `double getIncrementer()`.

## PolarFunction
An extension of the BinaryFunction is the PolarFunction which is essentially a Binary function where:  
`(y = sin(t) * r(t), x = cos(t) * r(t)), where 0 < t < 2π`  
Then we can add r(t) = Your polar function here
  - Eg: A spiral (r(t) = 3t)  
  - In Java this would be:
    ``` Java
    PolarFunction spiral = new PolarFunction(){
       public double r(double t){
          return 3 * t;
       }
    }
    ```
## PointSlopeLine
An extension of the UnaryFunction, the PointSlopeSLine, is as the name suggests, a Point-Slope Line, the `drawOnX` parameter is automatically set in the constructor (to avoid division by zero errors)  
The PointSlopeLine has a different constructor from everything else:  
`new PointSlopeLine(Point a, Point b)` or `public PointSlopeLine(Vector2Precise a, Vector2Precise b)`  