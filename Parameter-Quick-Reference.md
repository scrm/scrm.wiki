# General Syntax
scrm's syntax is similar to the one introduced by Hudson's famous `ms`:

    scrm <n_samp> <rep> [...]

where `n_samp` is the total number of samples taken (in all populations and at all times). `rep` is the number of independent loci/chromosomes to generate.

# Parameters

## Recombination
* __-r `R` `L`__: Set recombination rate to R = 4*N0*r and the length of all loci to L base pairs. r is the recombination rate per locus.
* __-l `l`__: Use approximation rather than simulating the exact ARG. Within a sliding window of length `l` base pairs all linkage information is considered when building the genealogy. To positions outside of this window, some linkage  is ignored. Setting l=0 produces the SMC' and l=-1 or l>L deactivates approximation. 

## Population structure & migration
* __-I__ `pop_number` `s1` ... `sn` [ `M` ]:
* __-M__
* __-m__

## Population size changes
* __-N__
* __-n__
* __-G__
* __-g__

## Summary Statistics
* __-t__ `θ`: Set the mutation rate to `θ`, which equals 4*N0*u, we u is the neutral mutation rate per locus. If this options is given, scrm generates the segregating sites output.
* __-T__: Output the local genealogies in newick format.
* __-L__: Output the TMRCA and the local tree length for each segment (behaves different to ms).
* __-oSFS__: Outputs the the site frequency spectrum. Requires that the mutation rate θ is given with the '-t' option.

## Other
* __-seed__ \<SEED\>: Specify a seed for the simulation. Integer Number.

# Time specific parameters
## Population structure & migration
* __-eI__ \<time\> \<s1\> ... \<sn\>
* __-eM__
* __-em__

## Population size changes
* __-eN__
* __-en__
* __-eg__
* __-eG__