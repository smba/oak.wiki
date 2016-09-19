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

```php
if (unknown_function()) {
   $x = 0;
} else {
   $x = 1;
}
echo $x; // --> Choice(α[unknown_function()], 0, 1) or β[...]
```
```php
while ($condition) {
   echo "iteration";
   ...
}
```

* Control flow splitting / merging, loops, choices
# MultiSE vs Path splitting, degree of accuracy, concolic execution