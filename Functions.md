## Functions
Functions are the method for actually drawing (there are two others) to the plane  
They can be added by the following methods this directly makes a call to the internal call FunctionManager which draws and deals with functions, then calls the recalculate() method  
``` Java
// cp is an instance of CoordinatePlane
cp.addFunction(UnaryFunction f);
cp.addFunction(BinaryFunction f);
```
## Function hierarchy  
There are two main types of functions
- [UnaryFunction](https://github.com/abc123me/ScientificCalculator/wiki/UnaryFunction)
  - PointSlopeLine
- BinaryFunction
  - PolarFunction

  