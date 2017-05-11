# Functions
Functions are the method for actually drawing (there are two others) to the plane  
They can be added by the following methods this directly makes a call to the internal call FunctionManager which draws and deals with functions, then calls the recalculate() method  
``` Java
// cp is an instance of CoordinatePlane
cp.addFunction(UnaryFunction f);
cp.addFunction(BinaryFunction f);
```
## Function hierarchy  
There are two main types of functions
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
- Let's make it graph on the x-axis! `quad.drawOnX = true;`

  