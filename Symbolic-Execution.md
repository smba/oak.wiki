#  Why symbolic execution / dynamic analysis?
* Introduction of symbol values: unknown functions, recursion, undecidable/unevaluatable expressions
```php
$x = input(); // unknown function --> symbolic return value α
$y = 2;
$z = $x + $y; // α + 2, unevaluatable --> new symbolic value β
```

```php
function fib($n) {
   if ($n < 2) { 
      return 1; 
   }
   else { 
      return fib($n - 1) + fib($n - 2)
   }
}
$x = input(); // unknown function --> symbolic return value α
$y = fib($x);
```
* Control flow splitting / merging, loops, choices
# MultiSE vs Path splitting, degree of accuracy, concolic execution