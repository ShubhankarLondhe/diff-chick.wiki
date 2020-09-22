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

20:	1	60024	403460
20:	60025	62654	403461
20:	62655	66475	403462
20:	66476	71941	403463
20:	71942	73977	403464




