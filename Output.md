# Output Format

As the command line arguments, scrm's output is build to mimic the one of ms. Here is an example.

    scrm 4 2 -t 5
    2052984505

    //
    segsites: 6
    positions: 0.0179738 0.465467 0.553021 0.713282 0.726011 0.761832 
    000010
    001110
    000010
    110001

    //
    segsites: 2
    positions: 0.276044 0.313401 
    10
    11
    00
    00

This first two lines are the executed command and the used random seed. These two lines are sufficient to reproduce the simulation. To reproduce this run, call the command with the printed seed: `scrm 4 2 -t 5 -seed 2052984505`.

Next, we have two blocks in the output, each beginning with `\\`. Each block represents the summary statistics for a single locus. Here, we only ask for the segregating sites summary statistic, which tells us that we have 6 SNPs in the first locus, and 2 SNPs in the second one. What follows are the positions of the SNPs on the chromosome (where 0 to 1 mark the ends of the chromosome) and a matrix that tells use if a SNP (row) is present (1) or absent (0) in each of the four individuals (columns).

## Trees
The options `-T` prints the local trees in Newick format:

    scrm 4 1 -T
    3950440499
    
    //
    (((1:0.0512222,2:0.0512222):0.10392,3:0.155142):0.0471195,4:0.202262);

If used with recombination, a number before each tree indicates the number of sequences positions for with this tree is valid:

    scrm 4 1 -T -r 1 100
    1997945978
    
    //
    [66]((3:0.0368455,1:0.0368455):1.40615,(4:0.234725,2:0.234725):1.20828);
    [11]((4:0.234725,2:0.234725):1.13207,(3:0.0368455,1:0.0368455):1.32995);
    [23]((4:0.234725,2:0.234725):1.90523,(3:0.0368455,1:0.0368455):2.10311);

Here, the first tree spans over the first 66 base, the second one over the next 11 and the last is valid for the last 23 bases.

Also you can use `-O` instead of `-T` to use the oriented forest format:

    scrm 4 1 -O -r 1 100
    4027228708

    //
    {"duration":82, "pi":[6,5,6,5,7,7,0], "heights":[0,0,0,0,1524.89,4643.56,34209.5]}
    {"duration":9, "pi":[6,5,6,5,7,7,0], "heights":[0,0,0,0,1524.89,4643.56,34209.5]}
    {"duration":9, "pi":[6,5,6,5,7,7,0], "heights":[0,0,0,0,1524.89,4643.56,36788.3]}

This is a JSON string where duration is again the number of positions for which each tree is valid. Nodes are sorted. The `pi` vector gives the position of each nodes parent (e.g. Node 1 and Node 3 have Node 6 as parent, which itself has the root Node 7 as parent). The `heights` vector gives the height/time for each node.

## TMRCA and tree length
The `-L` options prints the TMRCA an the length of the total tree for each segment in coalescent time units. 

    scrm 4 1 -L -r 1 100
    1997945978

    //
    time:	1.443   	3.15757
    time:	1.36679 	3.00516
    time:	2.13995 	4.55148

## Site Frequency Spectrum
If you use `-oSFS` along with `-t`, a site frequency spectrum for the complete sample is generated:

    scrm 4 1 -t 5 -oSFS
    2428761806

    //
    segsites: 2
    positions: 0.347745 0.780384 
    00
    10
    00
    11
    SFS: 1 1 0 

