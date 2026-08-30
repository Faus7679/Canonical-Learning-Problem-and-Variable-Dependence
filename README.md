# Canonical Learning Problem and Variable Dependence

Consider a model of learning from examples that predicts the temperature on a given date from historical meteorological data for a given location. Using the general theoretical model of learning from examples, explain the following elements of the model.

## Contents

See **[Theory_Assessment.md](Theory_Assessment.md)** for the full theory assessment, which covers:

### Part 1 – Canonical Learning Problem (Temperature Prediction)
- **A.** The generator of the data, G
- **B.** The training set (x, y)
- **C.** The supervisor S
- **D.** The goal of the learning machine LM
- **E.** Independently and identically distributed vectors x
- **F.** Probability distribution function F(x)
- **G.** Conditional distribution function F(y|x)
- **H.** Criterion of quality
- **I.** The minimisation problem
- **J.** The empirical distribution function
- **K.** The application of the Glivenko-Cantelli Theorem

### Part 2 – Variance of a Sum
Proof that `var[X + Y] = var[X] + var[Y] + 2 cov[X, Y]`.

### Part 3 – Pairwise vs Mutual Independence
Counter-example showing that pairwise independence between all pairs of variables does not necessarily imply mutual independence.
