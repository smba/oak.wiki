# Measurements
For the analysis performed by Oak, we measure completeness and correctness with respect to the generated output. To do so, we approach both measurements with different metrics.

## Completeness
In order to measure completeness, we compare the outcome of found string literals to those who are expected to be part of the output: A string literal is called an output candidate if there exists an execution path from at least one entry point to an output-generating statement (e.g., `echo` or `print`) with the result that this literal is part of the program’s output.

In absence of ground truth for string literal coverage, we use a heuristic in order to determine whether or not a string literal is an output candidate. We consider a string literal to be a prospective output candidate if 
* it contains at least an less-than (`<`) or greater-than character (`>`) respectively,
* it does not contain an underscore character (`_`) or 
* it contains a whitespace character (`" "`).

For this heuristic we manually evaluated precision and recall from a sample of N string literals of the PHP corpus. For our corpus of PHP systems precision was XX and recall was XX.

Comparable analysis was performed by XX, hence we included the case study's projects in our PHP corpus.

## Correctness
In order to evaluate correctness of our analysis we measure syntactical compliance.
Therefore we transform predicted output by our analysis to a regular expression where
symbols denote wildcard expressions, output by loops denotes repeitited expressions and
choices denote alternative expressions. For every entriy point, the constructed regular
expression is compared against the concrete output to see whether it matches or not.
