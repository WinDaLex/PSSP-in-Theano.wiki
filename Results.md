# Results

The best modern methods of secondary structure prediction in proteins reach about 80% accuracy.

I have implemented an artificial neural network which can reach 78% Q3 accuracy. It is very very close to the state-of-the-art 80% Q3 accuracy. I used a Python deep learning library named Theano to build a three layers' neural network. The size of the input layer, the hidden layer and the output layer are 380, 100, 3 respectively. In the beginning, I can only get almost 70% Q3 accuracy. And then, I used MSA which is Multiple Sequence Alignment to improve my prediction. I reached 78% Q3 accuracy. To be specific, I used standalone blast+ to get PSSMs (Position Specific Scoring Matrix) as inputs of my neural network. Now, I am going to generate PSSMs from larger data sets to see whether I can overcome 78%.

## CASP

CASP, which stands for Critical Assessment of Techniques for Protein Structure Prediction, is a community-wide experiment for protein structure prediction taking place every two years since 1994. CASP provides with an opportunity to assess the quality of available human, non-automated methodology (human category) and automatic servers for protein structure prediction (server category, introduced in the CASP7). [1][2]

***

**Table 1.** Overall Q3 accuracy (%) of TorusDBN, PSIPRED on ASTRAL30 and CASP9 test data sets.

| Dataset  | TorusDBN | PSIPRED-PDB | PSIPRED-NR |
|:---------|:--------:|:-----------:|:----------:| 
| ASTRAL30 |    62    |     77      |     80     |
| CASP9    |    61    |     75      |     81     |

***

**Table 2.** Classification Q3 recall (%) of TorusDBN, PSIPRED on ASTRAL30 test dataset.

* TorusDBN

|         | Helix | Strand | Coil |
|:--------|:-----:|:------:|:----:| 
| Helix   |  69   |   30   |  23  |
| Strand  |   7   |   33   |   6  |
| Coil    |  24   |   37   |  71  |
| Overall |  62   |        |      |

* PSIPRED-PDB

|         | Helix | Strand | Coil |
|:--------|:-----:|:------:|:----:| 
| Helix   |  77   |    5   |   9  |
| Strand  |   3   |   66   |   8  |
| Coil    |  20   |   29   |  83  |
| Overall |  77   |        |      |

* PSIPRED-NR

|         | Helix | Strand | Coil |
|:--------|:-----:|:------:|:----:| 
| Helix   |  79   |    3   |   6  |
| Strand  |   1   |   68   |   6  |
| Coil    |  20   |   29   |  88  |
| Overall |  80   |        |      |

***

**Table 3.** Classification Q3 recall (%) of TorusDBN, PSIPRED on CASP9 test dataset.

* TorusDBN

|         | Helix | Strand | Coil |
|:--------|:-----:|:------:|:----:| 
| Helix   |  72   |   31   |  24  |
| Strand  |   6   |   30   |   5  |
| Coil    |  22   |   39   |  71  |
| Overall |  61   |        |      |

* PSIPRED-PDB

|         | Helix | Strand | Coil |
|:--------|:-----:|:------:|:----:| 
| Helix   |  77   |    6   |  10  |
| Strand  |   4   |   62   |  10  |
| Coil    |  19   |   32   |  80  |
| Overall |  75   |        |      |

* PSIPRED-NR

|         | Helix | Strand | Coil |
|:--------|:-----:|:------:|:----:| 
| Helix   |  82   |    2   |   7  |
| Strand  |   1   |   69   |   7  |
| Coil    |  17   |   29   |  86  |
| Overall |  81   |        |      |

***

* ASTRAL30

|         | TorusDBN | PSIPRED-PDB | PSIPRED-NR |
|:--------|:--------:|:-----------:|:----------:| 
| Helix   |    69    |     77      |     79     |
| Strand  |    33    |     66      |     68     |
| Coil    |    71    |     83      |     88     |
| Overall |    62    |     77      |     80     |

* CASP 9

|         | TorusDBN | PSIPRED-PDB | PSIPRED-NR |
|:--------|:--------:|:-----------:|:----------:| 
| Helix   |    72    |     77      |     82     |
| Strand  |    30    |     62      |     69     |
| Coil    |    71    |     80      |     86     |
| Overall |    61    |     75      |     81     |

## Reference

1. Protein structure prediction. (2015, February 14). In _Wikipedia, The Free Encyclopedia_. Retrieved 21:35, April 22, 2015, from http://en.wikipedia.org/w/index.php?title=Protein_structure_prediction&oldid=647104797

2. Battey JN, Kopp J, Bordoli L, Read RJ, Clarke ND, Schwede T; Kopp; Bordoli; Read; Clarke; Schwede (2007). "Automated server predictions in CASP7". _Proteins_ 69 (Suppl 8): 68–82. doi:10.1002/prot.21761. PMID 17894354

3. Li, Dahl, Vannucci, Joo, Tsai (2014), Bayesian Model of Protein Primary Sequence for Secondary Structure Prediction (http://dahl.byu.edu/software/bamboo/)