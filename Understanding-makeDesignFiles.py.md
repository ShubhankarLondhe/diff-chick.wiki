makeDesignFiles.py is used to generate the required files to run CHiCAGO. These files contain information on the regions around the baits that have been specified in the .baitmap file.

## Inputs to the Code:

The following parameters are given to the code:

1. Minimum fragment length (minFragLen) - Only consider the restriction fragments which are longer than this parameter.
2. Maximum fragment length (maxFragLen) - Only consider the restriction fragments which are shorter than this parameter.
3. Maximum length for Brownian estimation (maxLBrownEst) - The Brownian estimation of a bait fragment is only done with other fragments that are at a distance less than this parameter (since at large distance, the contribution to the estimate is very low).
4. Bin size (binsize) - Sizes of the bins which will be created around the bait fragment.
5. Remove bait-to-bait comparison (removeb2b) - A boolean parameter to exclude bait-to-bait interactions from the calculation of the estimates.
6. Remove adjacent (removeAdjacent) - A boolean parameter to exclude interaction between bait fragments and their adjacent fragments from the calculation of the estimates.
7. Restriction map file (rmapfile) - path to the .rmap file.
8. Bait map file (baitmapfile) - path to the .baitmap file.
9. Prefix for output files (outfilePrefix).
10. Design directory address (designDir).

The code is called using the command:

python makeDesignFiles.py [--minFragLen =  ] <BR>[--maxFragLen =  ]  <BR>[--maxLBrownEst =  ] <BR>[--binsize =  ] <BR>[--removeb2b = True] <BR>[--removeAdjacent = True] <BR>[--rmapfile = <designDir>/.rmap] <BR>[--baitmapfile = <designDir>/.baitmap] <BR>[--outfilePrefix = ] <BR>[--designDir = .]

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

_Note: All the fragments that are present in this file will be called **"fragments"**._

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

_Note: All the fragments that are present in this file will be called **"baits"**._

## Output of the code:

The code outputs 3 files: .poe file, .npb file, and .nbpb file.

**Description of the .poe file:**

```
#	minFragLen=150	maxFragLen=40000	maxLBrownEst=1500000	binsize=20000	removeb2b=True	removeAdjacent=True	rmapfile=./h19_chr20and21.rmap	baitmapfile=./h19_chr20and21.baitmap
403463	403461	7869
403463	403465	5827
403463	403466	11771
403463	403467	19559
```
The first line of the file describes the parameters given to the code. 

Each subsequent line describes a bait-fragment pair. The columns are as follows:

1. Column 1 - describes the bait ID.<BR>
2. Column 2 - describes the fragment ID.<BR>
3. Column 3 - describes the distance between these 2 IDs.

It is important to note that not all bait-fragment pair is considered. The distance between a bait and a fragment is calculated and written to this file only if these conditions are satisfied:

1. The length of the fragment is more than the minimum length given by minFragLen.<BR>
2. The length of the fragment is less than the maximum length given by maxFragLen.<BR>
3. If removeb2b is True, then the fragment should not be a bait itself. (As stated earlier, baits are a subset of fragments. Hence all the baits are also found in fragments list) <BR>
4. If removeAdjacent is True, then the fragment adjacent to the bait is not considered.<BR>
5. If the distance between bait and fragment is more than the value specified in maxLBrownEst, then the fragment is not considered.







