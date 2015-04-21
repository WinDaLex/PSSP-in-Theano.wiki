# Results

I have implemented an artificial neural network which can reach 78% Q3 accuracy. It is very very close to the state-of-the-art 80% Q3 accuracy. I used a Python deep learning library named Theano to build a three layers' neural network. The size of the input layer, the hidden layer and the output layer are 380, 100, 3 respectively. In the beginning, I can only get almost 70% Q3 accuracy. And then, I used MSA which is Multiple Sequence Alignment to improve my prediction. I reached 78% Q3 accuracy. To be specific, I used standalone blast+ to get PSSMs (Position Specific Scoring Matrix) as inputs of my neural network. Now, I am going to generate PSSMs from larger data sets to see whether I can overcome 78%.

**Table 1.** Overall Q3 accuracy (%) of TorusDBN, PSIPRED.

| Dataset  | TorusDBN | PSIPRED-PDB | PSIPRED-NR |
|:---------|:--------:|:-----------:|:----------:| 
| ASTRAL30 |    62    |     77      |     80     |
| CASP9    |    61    |     75      |     81     |