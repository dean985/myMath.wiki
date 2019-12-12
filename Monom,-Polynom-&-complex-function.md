## those java libraries represent simple arithmetic functions 
  the library contain the classes `Monom`,`Polynom` and `ComplexFunction`.

  the interface `Polynom_able`

  and the testers `Monomtest`, `Polynomtest`.

### Monom class:

#### Constructors:

1) `Monom(double a, int b)` - Creates Monom with coefficent .

2) `Monom(String s)` - Creates polynomial from String. F.E. s = "6x^2"

#### Methods:

1) `Monom getNewZeroMonom()` - the function return a monom with zero value
2) `double get_coefficient()` - the function return a double value of the coefficient
3) `int get_power()` - the function return a int value of the power

4) `Comparator<Monom> getComp()` - comperator function, return the comperator value from the comperator class.

5) `void set_coefficient(double a)` - set the _coefficient in the monom with the given value a.

6) `void set_power(int p)` - set the _power in the monom with the given value p.

7) `Monom derivative()` - this method returns the derivative monom of this.

8) `double f(double x)` - Return the value of the monom at a specific value of x

9) `boolean isZero()` - return if the coeffcient == 0 then return true and set power to 0

10) `boolean equals(Monom m)` -   A method to determine whether two monoms are equal The coefficient comparison is being applies using EPSILON. Two coefficients are considered equal when their difference is less or equal to EPSILON

11) `void add(Monom m)` - add the recived monom to the current monom if the power is diffrent throw exaption

12) `void multiply(Monom d)` - Multiply two monoms. coefficient and power are being multiplied seperatly.

13) `String toString()` - Creates a human-readable string of a monom.




### Polynom class:

#### Constructors:

1) `Polynom()` - Creates zearo monom which defined as "0x^0".

2) `Polynom(String s)` - Creates polynomial from String. F.E. s = "x^2+2x+3"

#### Methods:

1) `double f(double x)` - return the y valu of the polynom for given x value.

2) `void add(Polynom_able p1)` - add the given polynom to the current polynom object, the answer get it to the currnt polynom object.

3) `void add(Monom m1)` - add the given Monom to the current polynom.

4) `void substract(Polynom_able p1)` - substract the given polynom_able with the current polynom the answer it put in the current polynom object.

5) `void multiply(Polynom_able p1)` - multiply the given object polynom_able with the current polynom the answer get in to the current polynom object

6) `void multiply(Monom m1)` - multiply the given object monom with the current polynom the answer get in to the current polynom object

7) `boolean isZero()` - return true when the polynom is zero which mean it contain zero Monom.

8) `double root(double x0, double x1, double eps)` - return the root value of function btween the x0 and the x1 in precision of epsilon.

9) `Polynom_able copy()` - return a deep copy of the calling polynom object

10) `Polynom_able derivative()` - return a Polynom_able derivative of the calling polynom object

11) `double area(double x0, double x1, double eps)` - return the area in the called polynom between x0 and x1 in precision of epsilon.

12) `Iterator<Monom> iteretor()` - an Iterator for the polynom terms. 

13) `boolean equals(Polynom_able p1)` - return true when the current polynom object is equle to the the given polynom_able object else return false.


14) `String toString()` - string the polynom terms.



### ComplexFunction class:

`ComplexFunction` class represents a complex function of type `y=Op(f1(x), f2(x))`, where both f1, f2 are functions (`Polynom` , `Monom` or `ComplexFunction`), y and x are real numbers and Op is an operation:
* `plus` - Addition.
* `mul` - Multiplication.
* `div` - Division.
* `max` - Max.
* `min` - Min.
* `comp` - Function composition.

#### Constructors:

1) `public ComplexFunction()` - Default constructor.

2) `public ComplexFunction(String string, function left, function right)` - Constructor that gets 2 functions, and a string. That string will be processed and then determine the type of the operation for the 2 functions.

3) `public ComplexFunction (Operation o, function left, function right)` - Constructor that gets the operation and 2 functions.

4) `public ComplexFunction(function left)` - A constructor that receives only one function. Operation is `none` and `function right` is `null`

#### Methods:

1) `public double f(double x)` - A method to determine the value of 'x' in this ComplexFunction.

2) `public int splitExp (String s, int t)` - A function that is used by `initFromString`. This function splits the expression into two elements.

3) `public function initFromString(String s)` - Method to transform a string from the form of `mul(x,x+2)` to ComplexFunction.

4) `public String toString()` - Inverse function of `initFromString`. Transforms ComplexFunction to a String. 

5) `public function copy()` - Makes deep-copy of ComplexFunction.

6) `public void plus(function f1)` - Adds `f1` to this ComplexFunction.

7) `public void mul(function f1)` - Multiplies f1 and this ComplexFunction.

8) `public void div(function f1)` - Divides this ComplexFunction by function `f1`.

9) `public void max(function f1)` - Maximum method for this ComplexFunction and a function `f1`.

10) `public void min(function f1)` - Minimum method for this ComplexFunction and a function 'f1'.

11) `public void comp(function f1)` - This method wrap the `f1` ComplexFunction with this function: `this.f(f1(x))`.

12) `public boolean equals (Object o)` - This method checks that two function (FROM TYPE complexFunction) are equal by their value.

13) `public function left()` - This method return the `right` function of this ComplexFunction.

14) `public function right()` - This method return the `left` function of this ComplexFunction.

15) `public Operation getOp()` - This method return the `Operation` of this ComplexFunction.




