# Command Line Parameters

## General Syntax
scrm's general syntax is similar to the one Hudson's famous `ms`:

    scrm <n_samp> <rep> [...]

where `n_samp` is the total number of samples taken (in all populations and at all times). `rep` is the number of independent loci/chromosomes to generate.

## Parameters

### Recombination
* __-r \<R\> \<L\>__: Set reombination rate to R and the length of all loci to L basepairs.
* __-l \<ewl\>__: Set the length of the exact window to ewl

### Population structure & migration
* __-I__, __-eI__
* __-M__, __-eM__
* __-m__, __-em__

### Population size changes
* __-N__, __-eN__
* __-n__, __-en__
* __-g__, __-eg__
* __-G__, __-eG__

### Summary Statistics
* __-t__
* __-T__
* __-L__
* __-oJSFS__

### Other
* __-seed__ \<SEED\>: Use a specific seed for the simulation. Integer Number
between $1$ and $2^32$.
