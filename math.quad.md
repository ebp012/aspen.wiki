The `math.quad.zeroM(a, b, c)` and `math.quad.zeroP(a, b, c)` calculate the zeroes of a quadratic equation through the quadratic formulae:
x₁ = (-b-√(b²-4ac))/2a and x₂ = (-b+√(b²-4ac))/2a,
thus yielding the real zeroes of a quadratic equation.

For example, the code:
```
aspen.print("x = " + math.quad.zeroM(1,1,0) + ", " + math.quad.zeroP(1,1,0));
```
shall yield the result of:
```
x = -1, 0
```
because -1 and 0 are the zeroes of the quadratic equation f(x) = 1x² + 1x + 0.