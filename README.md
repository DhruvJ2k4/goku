<p align="center"><a href="https://dhruvj2k4.github.io/sketches/logistic/"><img width="160" src=".github/readme/logistic.png" alt="A sigmoid curve and a single probability estimate"></a></p>

# Logistic regression from first principles

**[Move the slope and the threshold](https://dhruvj2k4.github.io/sketches/logistic/)** · [Open the worked notebook](Bias2_0.ipynb)

I used this notebook to connect the equations for logistic regression and gradient descent to the implementation. Start with the sigmoid, then follow the weight updates.

$$
\sigma(z) = \frac{1}{1 + e^{-z}}
$$

The sigmoid maps a linear score to a value between zero and one. Turning that value into a yes or no requires a second choice, the decision threshold.

[Explore what that threshold changes in a synthetic lending study →](https://dhruvj2k4.github.io/lab/#loans)
