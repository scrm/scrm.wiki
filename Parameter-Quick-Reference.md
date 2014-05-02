<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=default"></script>

# Command Line Parameters

## General Syntax
scrm's syntax is similar to the one introduced by Hudson's famous `ms`:

    scrm <n_samp> <rep> [...]

where `n_samp` is the total number of samples taken (in all populations and at all times). `rep` is the number of independent loci/chromosomes to generate.

## Parameters

### Recombination
* __-r \<R\> \<L\>__: Set reombination rate to R and the length of all loci to L basepairs.
* __-l \<ewl\>__: Set the length of the exact window to ewl

### Population structure & migration
* __-I__ \<pop_number\> \<s1\> ... \<sn\> [\<M\>]:
* __-M__
* __-m__

### Population size changes
* __-N__
* __-n__
* __-G__
* __-g__

### Summary Statistics
* __-t__
* __-T__
* __-L__
* __-oJSFS__

### Other
* __-seed__ \<SEED\>: Use a specific seed for the simulation. Integer Number
between 1 and 2^32. The used seed is displayed in the second line of the simulation output.

## Time specific parameters
### Population structure & migration
* __-eI__ \<time\> \<s1\> ... \<sn\>
* __-eM__
* __-em__

### Population size changes
* __-eN__
* __-en__
* __-eg__
* __-eG__