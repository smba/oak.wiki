#  Why symbolic execution / dynamic analysis?
* Introduction of symbol values: unknown functions, recursion, undecidable/unevaluatable expressions
```php
$x = input();
$y = 2;
$z = $x + $y;
```
* Control flow splitting / merging, loops, choices
# MultiSE vs Path splitting, degree of accuracy, concolic execution