# Methods

## Data Set

We use the same training set and test sets from "bamboo" [1]. The relevant description in that paper is following:

The secondary structure data was derived from the ASTRAL SCOP 1.75 structure set [] filtered at 95% sequence identity. This structure set consisted of 15,470 individual protein domains from the PDB (Protein Data Bank) whose length range from 22 to 1,419 amino acids and total 2,751,815 amino acids. Besides the training data, we used two test sets. The first test set is the current release of SCOPe 2.03 data set filtered at 30% sequence identity (ASTRAL30). In this ASTRAL30 set, we included the domains that are not included in 1.75 version and only included in 2.03 version. The transmembrane proteins were also exclude and this gave 2,794 domains. The data set integrity was further tested by breaking down into the actual segments. When the structure has missing residues, the chain was split into separate sequences and omitted in this study if a chain is shorter than 25 residues. This produced 3,344 chains with 523,332 amino acids. The second test set was created from the targets used in CASP9 experiments in 2010 []. The CASP9 set includes 147 structures, and the same cleanup procedure produced 203 chains with 23,298 amino acids.

also good for comparing.


### MSA

Sequence profiles. Each residue is encoded using 20 real numbers (rather than by a one and 19 zeros) representing the frequency with which each of the 20 amino acids occur at that position in the alignment. Approx. 6% improvement in prediction accuracy.

PSSM, which is Position-Specific Scoring Matrix...

The database searched is the RefSeq database from NCBI. The Reference Sequence (RefSeq) collection provides a comprehensive, integrated, non-redundant, well-annotated set of sequences, including genomic DNA, transcripts, and proteins. **Size, Date**


## Neural Networks

In this prediction system, there are two neural networks. One of them is a sequence-to-structure network, which use protein sequence as inputs and predict the possibilities of secondary structures. And the another use the output of first network, and predict the same result as the former. The second network can take the correlation of consecutive patterns into account. That can bring approximately 2% improvement.

### Architecture

The first-level neural network is a 19(20)-100-3 network, i.e. a net with an input window of 19, which means 380 input nodes, one hundred hidden nodes in a single hidden layer and three outputs.

### Theano


## Reference

1. Bamboo: Bayesian Model of Protein Primary Sequence for Secondary Structure Prediction - http://bamboo.byu.edu/users/dahl/bamboo.byu.edu/