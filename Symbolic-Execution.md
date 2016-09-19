#  Why symbolic execution / dynamic analysis?
Approximation of generated output by dynamic web applications.

## Introduction to Symbolic Execution
This section gives a brief introduction to the execution routine used in our symbolic interpreter. Aside from concrete values, we use symbol values whenever a value cannot be represented by a concrete value, such as executing an undefined function, evaluating an expression which itself contains a symbol value or if we are missing context information, such as user input, database access etc.

### Symbol values
First, we introdce new symbol values whenever a function is unknown (e.g., not implemented standard library function) or undefined (not loaded), and, if we do not have enough information to evaluate an expression, as the snipped below illustrates. The function `input()` is unknown, hence we return a symbolic value. The expression `$x + $y` cannot be evaluated concretely due to the symbolic value of `$x`, so we introduce a new symbol value.
```php
$x = input(); // unknown function --> symbolic return value α[input()]
$y = 2;
$z = $x + $y; // α + 2, unevaluatable --> new symbolic value β[α + 2]
```
### Recursion 
Second, we can introduce symbol values for recursive function calls since we might encounter never-ending loop cycles otherwise. In the example snippet below, the function `fac($n)` computes the factorial of `$n` in a recursive manner, but we only execute the function block once. The result in this case is a choice value (conditional value) of either `1` or `α * β[fac(α)]` depeneding on the condition `α == 0`.
```php
function fac($n) {
   if ($n == 0) { return 1; }
   else { return $n * fac($n - 1); }
}
$x = input(); // unknown function --> symbolic return value α
$y = fac($x); // recursive function --> Choice(α == 0, 1, α * β[fac(α)])
```
### Control flow
Last, we take a look at branching and looping. For branching control flow, we might not always decide which branch to take (in this example, `unknown_function()` returns a symbolic value). So we are either bound to executing both paths under a corresponding path condition, or to decide whether a path is infeasible (i.e. a path condition cannot be true). We did not implement the latter approach so far.
```php
if (unknown_function()) {
   $x = 0;
} else {
   $x = 1;
}
echo $x; // --> Choice(α[unknown_function()], 0, 1) or β[...]
```
For this example, after splitting the control flow, we have two branches with definitions for variable `$x`. After merging the two different program states, we have one conditional definition for `$x` which is a choice value, thus, `0` if `unknown_function()` returns `true`, and `1` if `unknown_function()` returns `false`.

For loops in general (`foreach`, `while`, `for`, `do-while`), we only execute the loop block only once since we do not know how often a loop might have to be executed. 
```php
while ($condition) {
   echo "iteration";
   ...
}
```
## Accuracy
During the implementation of the symbolic interpreter, we started implementing additional concrete execution features including `foreach` loops, advanced array support (nesting (`$a['b']['c']`), a couple of standard library functions and modifying/resolving choices of arrays and arrays containing choices).

These features can be removed from the interpreter by deselecting the corresponding features from the configuration.
