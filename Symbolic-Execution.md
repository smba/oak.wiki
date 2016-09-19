#  Why symbolic execution / dynamic analysis?
* Introduction of symbol values: unknown functions, recursion, undecidable/unevaluatable expressions
```php
$x = input(); // unknown function --> symbolic return value α
$y = 2;
$z = $x + $y; // α + 2, unevaluatable --> new symbolic value β
```
* Control flow splitting / merging, loops, choices
# MultiSE vs Path splitting, degree of accuracy, concolic execution