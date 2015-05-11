## Protein Secondary Structure Prediction

Protein structure prediction is the prediction of the three-dimensional structure of a protein from its amino acid sequence — that is, the prediction of its folding and its secondary, tertiary, and quaternary structure from its primary structure.

### Importance of Determining Higher Order Protein Structure

Protein structure prediction is one of the most important goals pursued by bioinformatics and theoretical chemistry; it is highly critical in analyzing protein function and application like drug design.

##

Experimental methods for determining protein structure are quite time-consumping and expensive. In contrast to the slower increase in the number of known protein structures, an exploding number of known protein sequences has been produced every year. It is widely accepted that the amino acid sequence contains sufficient information to determine the three dimensional structure of a protein. Based on these reasons, scientists started to predict protein structure decades ago.

Accurate secondary structure prediction can improve fold recognition and ab initio protein structure prediction, classification of structural motifs, and refinement of sequence alignments.


Because ,  predict secondary structures of proteins from their primary sequences by using machine learning methods decades ago. Neural networks have been proved to be an effective way to do this work.

## Neural Networks

### What are neural networks?

Neural networks, which are more accurately called "artificial neural networks", are some famous powerful methods of machine learning. They are inspired by biological neural networks in the brain of animals. The architecture of a feedforward neural network which is what I used in this project looks like the following image:

![neural network architecture](https://upload.wikimedia.org/wikipedia/commons/thumb/4/46/Colored_neural_network.svg/450px-Colored_neural_network.svg.png)

### Why use neural networks to predict protein structures?

Because they are effective. Judging by the published results in the protein biochemistry literature, neural networks have produced the most accurate secondary structure predictions for the majority of the past decade. [1]

## Reference

1. Protein structure prediction. (2015, February 14). In Wikipedia, The Free Encyclopedia. Retrieved 21:21, April 23, 2015, from http://en.wikipedia.org/w/index.php?title=Protein_structure_prediction&oldid=647104797

1. Secondary Structure Prediction with Feed-Forward Nets: Introduction - http://www.biochem.ucl.ac.uk/~shepherd/sspred_tutorial/ss-intro.html

1. Secondary Structure Prediction with Feed-Forward Nets: Feed-Forward Networks - http://www.biochem.ucl.ac.uk/~shepherd/sspred_tutorial/ss-nn.html