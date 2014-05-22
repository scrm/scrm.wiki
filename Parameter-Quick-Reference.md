# General Syntax
scrm's syntax is similar to the one introduced by Hudson's famous `ms`:

    scrm <n_samp> <rep> [...]

where `n_samp` is the total number of samples taken (in all populations and at all times). `rep` is the number of independent loci/chromosomes to generate.

# Parameters

## Recombination
* `-r <R> <L>`: Set the recombination rate to _R = 4*N0*r_ and the length of all loci to L base pairs. _r_ is the recombination rate per locus.
* `-l <l>`: Use approximation rather than simulating the exact ARG. Within a sliding window of length _l_ base pairs all linkage information is considered when building the genealogy. To positions outside of this window, some linkage  is ignored. Setting _l=0_ produces the SMC' and _l=-1_ or _l>L_ deactivates the approximation. 

## Population structure & migration
In all commands, migrations rates _M = 4*N0*m_, where _m_ is the fraction of a population that is replaced with migrants from other populations each generation (looking forwards in time).
* `-I <npop> <s1> ... <sn> [<M>]`: Use an island model with _npop_ populations, where _s1_ to _sn_ individuals are sampled from population 1 to n, respectively. Optionally assume a symmetric migration rate of _M_.
* `-M <M>`: Assume a symmetric migration rate of _M/(npop-1)_. 
* `-m i j <M>`: Set the migration rate from population _j_ to population _i_ to _M_ (looking forward in time).

## Population size changes
* `-n i n`: Set the present day size of population _i_ to _n*N0_.
* `-G α`: Set the growth rate of all populations to _α_.
* `-g i α`: Set the growth rate of population _i_ to _α_.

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