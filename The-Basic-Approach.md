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

There are three target classes - helix, strand and coil - defined by collapsing the 8 structural classes given in DSSP according to the following rules:

```
DSSP classes:                 Prediction class:
    H, G                            helix
     E                              strand
B, I, S, T, e, g, h                 coil
```