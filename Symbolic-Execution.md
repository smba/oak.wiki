#  Why symbolic execution / dynamic analysis?
* Introduction of symbol values: unknown functions, recursion, undecidable/unevaluatable expressions
```php
$x = input(); // unknown function --> symbolic return value α[input()]
$y = 2;
$z = $x + $y; // α + 2, unevaluatable --> new symbolic value β[α + 2]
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
```php
function fac($n) {
   if ($n == 0) { return 1; }
   else { return $n * fac($n - 1); }
}
$x = input(); // unknown function --> symbolic return value α
$y = fac($x); // recursive function --> Choice(α == 0, 1, α * β[fac(α)])
```
* Control flow splitting / merging, loops, choices
# MultiSE vs Path splitting, degree of accuracy, concolic execution