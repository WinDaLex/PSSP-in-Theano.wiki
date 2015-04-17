# The Basic Approach

The following is a protein represented by an amino acid sequence and its secondary structure which we want to predict:

```
Amino Acid Sequences: LLRCRLPGGVITTKQWQAIDKFAGENTIYGSIRLTNRQTFQFHGILPVHQMLHSVGLDAL
Secondary Structure:  CCCCCCHHHCCCHHHHHHHHHHHHHHCCCCCCCCCCCCCEEECCCCCHHHHHHHCCCCCC
```

In this neural network, each training pair is of the form:

```
Pattern:    **LLRCRLPGGVITTKQWQ
Target:              H
```

Conventionally, there are three target classes - helix(H), strand(E) and coil(C) - defined by collapsing the original 8 structures defined in Dictionary of Protein Secondary Structure (DSSP) according to the following rules:

```
DSSP classes:                 Prediction class:
    H, G                          (H) helix
     E                            (E) strand
B, I, S, T, e, g, h               (C) coil
```


## Reference

1. Secondary Structure Prediction with Feed-Forward Nets: the Basics - http://www.biochem.ucl.ac.uk/~shepherd/sspred_tutorial/ss-pred-old.html