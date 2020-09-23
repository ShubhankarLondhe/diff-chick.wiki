makeDesignFiles.py is used to generate the required files to run CHiCAGO. These files contain information on the regions around the baits that have been specified in the .baitmap file.

## Inputs to the Code:

The following parameters are given to the code:

1. Minimum fragment length - Only consider the restriction fragments which are longer than this parameter.
2. Maximum fragment length - Only consider the restriction fragments which are shorter than this parameter.
3. Maximum length for Brownian estimation - The Brownian estimation of a bait fragment is only done with other fragments which are at a distance less than this parameter (since at large distance, the contribution to the estimate is very low).
4. Bin size - Sizes of the bins which will be created around the bait fragment.
5. Remove bait-to-bait comparison - A boolean parameter to exclude bait-to-bait interactions from the calculation of the estimates.
6. Remove adjacent - A boolean parameter to exclude interaction between bait fragments and their adjacent fragments from the calculation of the estimates.
7. Restriction map file - path to the .rmap file.
8. Bait map file - path to the .baitmap file.
9. Prefix for output files
10. Design directory address

The code is called using the command:

python makeDesignFiles.py [--minFragLen =  ] <BR>[--maxFragLen =  ]  <BR>[--maxLBrownEst =  ] <BR>[--binsize =  ] <BR>[--removeb2b = True] <BR>[--removeAdjacent = True] <BR>[--rmapfile = <designDir>/.rmap] <BR>[--baitmapfile = <designDir>/.baitmap] <BR>[--outfilePrefix = ]<BR>[--designDir = .]

There are 2 input files to the code: the .rmap file and the .baitmap file.

**Description of the .rmap file:**

The .rmap file contains information about the restriction fragments that have been produced during the experiment. The format of the file is as follows:

```
20	1	60024	403460
20	60025	62654	403461
20	62655	66475	403462
20	66476	71941	403463
20	71942	73977	403464
```
Each line describes a fragment.

Column 1: describes the chromosome on which the fragment is found.<BR>
Column 2: describes the position of the first nucleotide of the fragment.<BR>
Column 3: describes the position of the last nucleotide of the fragment.<BR>
Column 4: describes the fragment ID.

**Description of the .baitmap file:**

The bait fragments are a subset of the restriction fragments that are of interest. Studying the interaction between these baits to the rest of the genome is the objective of Capture Hi-C. The .baitmap file gives information on these bait fragments. The format of the file is as follows:

```
20	66476	71941	403463	DEFB125
20	119103	138049	403475	DEFB126
20	161620	170741	403482	DEFB128
20	206075	209203	403491	DEFB129
20	233983	239479	403499	DEFB132
```

Each line describes a bait fragment.

Column 1: the chromosome on which the bait fragment is found.<BR>
Column 2: the position of the first nucleotide of the bait fragment.<BR>
Column 3: the position of the last nucleotide of the bait fragment.<BR>
Column 4: the fragment ID corresponding to the .rmap file.<BR>
Column 5: the bait ID.

## Understanding the code:






