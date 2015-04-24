# The Basic Approach

The following is a protein represented by an amino acid sequence and its secondary structure which we want to predict:

```
Amino Acid Sequences: LLRCRLPGGVITTKQWQAIDKFAGENTIYGSIRLTNRQTFQFHGILPVHQMLHSVGLDAL
Secondary Structure:  CCCCCCHHHCCCHHHHHHHHHHHHHHCCCCCCCCCCCCCEEECCCCCHHHHHHHCCCCCC
```

In this neural network, each input output pair is of the form:

```
Pattern:    **LLRCRLPGGVITTKQWQ
Target:              H
```

i.e. each pattern is a window (whose size is 19 in this instance) onto a short segment of protein chain centred on the residue to be predicted (in this instance the central Ser residue which forms part of a helix). The extra symbol '*' is used for windows that overlap the terminal of a chain.

Conventionally, there are three target classes - helix(H), strand(E) and coil(C) - defined by collapsing the original 8 structures defined in Dictionary of Protein Secondary Structure (DSSP) according to the following rules:

```
DSSP classes:                 Prediction class:
    H, G                          (H) helix
     E                            (E) strand
B, I, S, T, e, g, h               (C) coil
```

Both the residues and target classes are encoded in unary format:
```
           A R N D C E Q G H I L K M F P S T W Y V
Ser:       0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0
Helix:     1 0 0
           H E C
```

Thus each pattern presented to the network comprises n*20 inputs for a window of size n (a gap is represented by 20 zeros, i.e. when the window overlaps the end of the chain)
## Reference

* Secondary Structure Prediction with Feed-Forward Nets: the Basics - http://www.biochem.ucl.ac.uk/~shepherd/sspred_tutorial/ss-pred-old.html