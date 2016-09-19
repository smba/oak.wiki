# Measurements
For the analysis performed by Oak, we measure completeness and correctness with respect to the generated output. To do so, we approach both measurements with different metrics.

## Completeness
In order to measure completeness, we compare the outcome of found string literals to those who are expected to be part of the output: A string literal is called an output candidate if there exists an execution path from at least one entry point to an output-generating statement (e.g., `echo` or `print`) with the result that this literal is part of the program’s output.

### Construct Validity
In absence of ground truth for string literal coverage, we use a heuristic in order to determine whether or not a string literal is an output candidate. The heuristic considers the following properties of a prospective output candidate to contain at least an less-than (`<`) or a greater-than character (`>`) or both.

For this heuristic we manually evaluated precision and recall from a sample of 400 string literals of the PHP corpus. For our corpus of PHP systems precision was ~94 % and recall was ~51 %.

## Reach Coverage / Output coverage
In order to measure how good our approximated symbolic output is, we measure its similarity to the expected output (all output candidates). This is addressed by two different metrics, reach coverage and output coverage.

Reach coverage describes the ratio of output candidates (strings responding to our heuristic) that are reached by the symbolic execution engine, for instance, if an expression is evaluated, and the total number of output candidates in the system. 

Output coverage describes the ratio of output candidates that are part of the symbolic output and the total number of output candidates in the system. By definition, the output coverage is not greater than the reach coverage. The ratio of output and reach coverage indicates the loss of reached ("touched") string literals and the actual output (coverage loss).

We evaluated reach and output coverage respectively for different PHP systems, the results can be found [here](https://docs.google.com/spreadsheets/d/1hNzJ5FL-eyfdkPOxFNKNW4lhLF43D8909gZ4NVGPH3k/edit#gid=0).


## Correctness
In order to evaluate correctness of our analysis we measure syntactical compliance.
Therefore we transform predicted output by our analysis to a regular expression where
symbols denote wildcard expressions, output by loops denotes repeitited expressions and
choices denote alternative expressions. For every entriy point, the constructed regular
expression is compared against the concrete output to see whether it matches or not.
