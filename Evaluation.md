# Measurements
For the analysis performed by Oak, we measure completeness and correctness with respect to the generated output. To do so, we approach both measurements with different metrics.

## Completeness
In order to measure completeness, we compare the outcome of found string literals to those who are expected to be part of the output: A string literal is called an output candidate if there exists an execution path from at least one entry point to an output-generating statement (e.g., `echo` or `print`) with the result that this literal is part of the program’s output.

### Construct Validity
In absence of ground truth for string literal coverage, we use a heuristic in order to determine whether or not a string literal is an output candidate. The heuristic considers the following properties of a prospective output candidate to satisfy at least one of these conditions:
* it contains at least an less-than (`<`) or a greater-than character (`>`),
* it does contains a blank space or
* it starts with an uppercase character, followed by a lowercase character.

Additionally, we exclude string literals that do at least satisfy one of the following two criteria:
* it contains an underscore character (`_`) or
* it is written in CamelCase.
For this heuristic we manually evaluated precision and recall from a sample of 150 string literals of the PHP corpus. For our corpus of PHP systems precision was 92.19 % and recall was 74.68 %.

Comparable analysis was performed by XX, hence we included the case study's projects in our PHP corpus.

[Coverage Evaluation](https://docs.google.com/spreadsheets/d/1hNzJ5FL-eyfdkPOxFNKNW4lhLF43D8909gZ4NVGPH3k/edit#gid=0)

## Correctness
In order to evaluate correctness of our analysis we measure syntactical compliance.
Therefore we transform predicted output by our analysis to a regular expression where
symbols denote wildcard expressions, output by loops denotes repeitited expressions and
choices denote alternative expressions. For every entriy point, the constructed regular
expression is compared against the concrete output to see whether it matches or not.
