# Math Foundations for Machine Learning

The math needed to read, train and debug a machine learning model: linear algebra, calculus, probability, statistics, optimization and gradient descent. Each section keeps to what models really use, with examples small enough to check by hand and the NumPy to reproduce them. A last part trains a classifier from scratch with all six, then covers the numerical problems that appear on real hardware.

**Assumptions:** you can read Python and remember high school algebra. The code uses Python 3 with NumPy 2.x and nothing else.

**Conventions:**
- Lowercase (`x`, `w`) is a number or a vector, uppercase (`X`, `W`) a matrix. `Xᵀ` is a transpose, `X @ W` a matrix product, `x · y` a dot product.
- `n` is the number of samples and `d` the number of features. A dataset `X` has shape `(n, d)`: one row per sample.
- `ln` is the natural logarithm, `norm(x)` the length of a vector.
- `# ->` shows the result.

**Verification status:** none of the code was run for this note, and the numerical results were worked out by hand. The code is illustrative and untested.

## Table of contents

- [1. Where the math shows up](#1-where-the-math-shows-up)

## 1. Where the math shows up

A model is a function with adjustable numbers, its **parameters**. Training looks for the parameters that make the function's outputs match the data:

```
 data X ---> model f(X; w) ---> prediction p ---> loss L(p, y) ---> one number: how wrong
                  ^                                     |
                  |                                     v
                  +---- w = w - lr * gradient <---- gradient of L with respect to w
```

| Step | Question | Branch of math | Section |
|---|---|---|---|
| Represent the data, run the model | How do inputs become outputs? | Linear algebra | 2 |
| Compute the gradient | How does the loss change if a weight changes? | Calculus | 3 |
| Choose the loss, read the output | What does a score of 0.9 mean? | Probability | 4 |
| Evaluate the result | Is this model really better, or lucky? | Statistics | 5 |
| State the problem | What exactly is being minimized? | Optimization | 6 |
| Update the weights | How do we get there? | Gradient descent | 7 |

**The running example.** Most sections reuse one problem: calibrating a sensor. Four raw readings `x` and the reference values `y` measured next to it:

| Raw reading `x` | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Reference `y` | 1.1 | 2.9 | 5.1 | 6.9 |

The model is a line, `p = w·x + b`, with two parameters. The best ones are `w = 1.96` and `b = 1.06`. Section 2 finds them by solving a linear system, section 7 by gradient descent. A neural network does the same thing with millions of parameters, and no formula for the answer.

---

Version 1 · 2026-12-10
