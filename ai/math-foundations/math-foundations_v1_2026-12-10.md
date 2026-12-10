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
- [2. Linear algebra](#2-linear-algebra)
- [3. Calculus](#3-calculus)
- [4. Probability](#4-probability)
- [5. Statistics](#5-statistics)
- [6. Optimization](#6-optimization)
- [7. Gradient descent](#7-gradient-descent)
- [8. Worked example: logistic regression from scratch](#8-worked-example-logistic-regression-from-scratch)
- [9. Numerical pitfalls](#9-numerical-pitfalls)
- [10. Cheat sheet](#10-cheat-sheet)
- [References](#references)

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

## 2. Linear algebra

### Vectors and the dot product

A **vector** is a list of numbers: a sensor sample, the pixels of an image, the embedding of a word. The **dot product** multiplies two vectors element by element and adds everything up:

```
a · b = a1*b1 + a2*b2 + ... = norm(a) * norm(b) * cos(angle)

[3, 4] · [4, 3] = 12 + 12 = 24
```

It measures how much two vectors point the same way: positive if they agree, 0 if they are perpendicular, negative if they oppose. A neuron is a dot product between its inputs and its weights, and so is each output of an FIR filter ([SDR note, section 4](../../hardware/sdr/sdr_v1.1_2026-12-08.md#4-filters-decimation-and-resampling)).

**Cosine similarity** removes the lengths and keeps the angle: `24 / (5 * 5) = 0.96`, nearly the same direction. It's how embeddings are compared in a semantic search.

### Norms

A **norm** is the size of a vector:

| Norm | Formula | For `[3, 4]` | Where it's used |
|---|---|---|---|
| L1 | Sum of absolute values | 7 | Regularization that sets weights to 0 (section 6) |
| L2 | Square root of the sum of squares | 5 | Distances, weight decay, gradient clipping |
| L∞ | Largest absolute value | 4 | Worst-case error |

### Matrices and shapes

A **matrix** is a grid of numbers, and also a function: multiplying by it turns a vector into another vector. Each output is the dot product of a row with the input:

```
[1 2]   [5]   [1*5 + 2*6]   [17]
[3 4] @ [6] = [3*5 + 4*6] = [39]
```

**Shapes decide everything.** In `A @ B` the inner sizes must match, and the outer sizes give the result:

```
(n, d) @ (d, k) -> (n, k)
```

A dense layer with 128 inputs and 64 outputs, on a batch of 32 samples:

```
X (32, 128) @ W (128, 64) + b (64,) -> (32, 64)
```

It has `128*64 + 64 = 8256` parameters: 33 KB in float32.

Three rules to remember:
- Order matters: `A @ B` is not `B @ A`.
- Transposing reverses a product: `(A @ B)ᵀ = Bᵀ @ Aᵀ`.
- Stacking linear layers is pointless without a nonlinearity (ReLU and others) between them: `W2 @ (W1 @ x)` is the single matrix `(W2 @ W1) @ x`.

### NumPy and the broadcasting trap

```python
import numpy as np

a = np.array([3., 4.])
b = np.array([4., 3.])
a @ b                        # -> 24.0       dot product
a * b                        # -> [12. 12.]  element by element
np.linalg.norm(a)            # -> 5.0

A = np.array([[1., 2.], [3., 4.]])
A @ np.array([5., 6.])       # -> [17. 39.]
A.T                          # transpose
A.sum(axis=0)                # -> [4. 6.]    one value per column
```

NumPy **broadcasts** arrays of different shapes: it stretches the dimensions of size 1. That is handy, and the source of a classic silent bug:

```python
p = np.zeros((100, 1))       # predictions, as a column
y = np.zeros(100)            # targets, as a flat array
(p - y).shape                # -> (100, 100), not (100,)
```

The loss computed from it is a plausible number, and wrong. Check shapes with an `assert`:

```python
assert p.shape == y.shape, (p.shape, y.shape)
```

### Linear systems and least squares

With a column of ones for `b`, the calibration problem becomes `A @ [w, b] = y`:

```
[0 1]           [1.1]
[1 1]   [w]     [2.9]
[2 1] @ [b]  =  [5.1]
[3 1]           [6.9]
```

Four equations and two unknowns: no line goes through all four points. **Least squares** takes the closest one, given by the **normal equations**:

```
(Aᵀ A) [w, b] = Aᵀ y

[14 6]   [w]   [33.8]
[ 6 4] @ [b] = [16.0]      ->  w = 1.96, b = 1.06
```

```python
x = np.array([0., 1., 2., 3.])
y = np.array([1.1, 2.9, 5.1, 6.9])
A = np.column_stack([x, np.ones_like(x)])
w, b = np.linalg.lstsq(A, y, rcond=None)[0]
```

Use `lstsq` or `solve`, not `np.linalg.inv`: computing the inverse is slower and less accurate.

### Rank, eigenvectors and SVD

The **rank** of a matrix is its number of independent columns. If one feature is a combination of others (a temperature in °C and the same in °F, plus the column of ones), the rank is too low, `AᵀA` has no inverse, and many weights fit equally well.

An **eigenvector** of a square matrix only gets stretched by it. The stretch is its **eigenvalue**:

```
[3 1]   [1]   [4]                        [3 1]   [ 1]   [ 2]
[1 3] @ [1] = [4]  (eigenvalue 4)        [1 3] @ [-1] = [-2]  (eigenvalue 2)
```

The **SVD** (singular value decomposition) does the same for any matrix, square or not: `A = U S Vᵀ`, where the singular values in `S` rank directions from most to least important. Keeping only the largest ones gives a smaller matrix that is nearly the same. A 512 × 512 layer approximated at rank 16 goes from 262,144 numbers to `2 * 512 * 16 = 16,384`. LoRA fine-tuning trains its weight updates in that form.

### PCA

**PCA** (principal component analysis) finds the directions along which the data varies most, and drops the rest. They are the eigenvectors of the covariance matrix, and each eigenvalue is the variance in its direction. If the covariance is the matrix above, the direction `[1, 1]` holds `4 / (4 + 2) = 67%` of the variance.

```python
def pca(X, k):
    Xc = X - X.mean(axis=0)                           # centering is mandatory
    U, S, Vt = np.linalg.svd(Xc, full_matrices=False)
    explained = S**2 / np.sum(S**2)                   # share of variance per component
    return Xc @ Vt[:k].T, explained[:k]               # (n, k)
```

Standardize first if the features have different units, or the one with the biggest numbers wins.

## 3. Calculus

### Derivatives

The **derivative** of `f` is its slope: how much the output changes for a small change of the input. If `f'(x) = 3`, raising `x` by 0.01 raises `f` by about 0.03.

| Function | Derivative | Seen in |
|---|---|---|
| `x^n` | `n x^(n-1)` | Squared error |
| `e^x` | `e^x` | Softmax |
| `ln x` | `1/x` | Cross-entropy |
| Sigmoid `s(x) = 1/(1 + e^-x)` | `s(x) (1 - s(x))`, at most 0.25 | Binary classification |
| `tanh x` | `1 - tanh²x`, at most 1 | Recurrent networks |
| ReLU `max(0, x)` | 0 if `x < 0`, 1 if `x > 0` | Most hidden layers |

### Gradients

With several inputs, a **partial derivative** moves one and freezes the others. The **gradient** collects them in a vector:

```
f(x, y) = x² + 3xy
gradient = [2x + 3y, 3x]        at (1, 2): [8, 3]
```

The gradient points in the direction of **steepest increase**, so going the opposite way decreases `f` the fastest. From (1, 2), where `f = 7`, a step of `-0.01 * [8, 3]` leads to (0.92, 1.97), where `f = 6.28`. That one step is gradient descent.

### The chain rule

When functions are nested, their derivatives multiply:

```
y = f(g(x))     dy/dx = f'(g(x)) * g'(x)
```

A network is a long chain of nested functions, so its gradient is a long product. This explains **vanishing gradients**: through ten sigmoid layers, the activations alone scale the gradient by at most `0.25^10`, about 1e-6, and the first layers stop learning. ReLU, whose slope is 1, normalization layers and residual connections are the usual answers.

### Backpropagation by hand

**Backpropagation** is the chain rule applied from the loss back to the weights, reusing each result. One neuron, with input `x = 2`, weights `w = 0.5` and `b = -1`, and target `y = 1`:

```
Forward                                  Backward
z = w*x + b  = 0                         dL/dp = -1/p           = -2
p = s(z)     = 0.5                       dL/dz = dL/dp * p(1-p) = -2 * 0.25 = -0.5
L = -ln(p)   = 0.693                     dL/dw = dL/dz * x      = -1
                                         dL/db = dL/dz * 1      = -0.5
```

Both gradients are negative, so both weights must go up. With a learning rate of 0.1 they become `w = 0.6` and `b = -0.95`. The new output is `s(0.25) = 0.562`, the loss falls to 0.576, and the neuron has learned a little.

`dL/dz = -0.5` is also `p - y`. This is no accident: with a sigmoid or softmax followed by cross-entropy, the gradient always simplifies to **prediction minus target**.

### Gradients of a layer

For `Z = X @ W + b`, if `G` is the gradient of the loss with respect to `Z`:

| Gradient of the loss with respect to | Formula | Shape |
|---|---|---|
| `W` | `Xᵀ @ G` | `(d, k)` |
| `b` | Sum of `G` over the rows | `(k,)` |
| `X`, passed to the previous layer | `G @ Wᵀ` | `(n, d)` |

A gradient always has the shape of the thing it's the gradient of. When in doubt, only one arrangement of the product gives the right shape.

Frameworks (PyTorch, JAX, TensorFlow) do this with **automatic differentiation** in reverse mode. One backward pass gives the gradient of every parameter for a few times the cost of the forward pass, but it has to keep the intermediate results. That's why training needs much more memory than inference, and why a microcontroller that runs a model often can't train it.

### Checking a gradient

A hand-written gradient can be checked against finite differences:

```python
def numeric_grad(f, w, h=1e-5):
    """Gradient of the scalar function f at w (a float64 array)."""
    g = np.zeros_like(w)
    for i in range(w.size):
        d = np.zeros_like(w)
        d.flat[i] = h
        g.flat[i] = (f(w + d) - f(w - d)) / (2 * h)
    return g
```

Compare with `norm(a - b) / (norm(a) + norm(b))`: below 1e-6 is good, above 1e-3 is a bug. Use float64: in float32 the subtraction loses most of the digits (section 9).

## 4. Probability

### The rules

| Rule | Formula | In words |
|---|---|---|
| Complement | `P(not A) = 1 - P(A)` | It happens or it doesn't |
| Conditional | `P(A\|B) = P(A and B) / P(B)` | Chance of A once B is known |
| Product | `P(A and B) = P(A\|B) P(B)` | Both |
| Independence | `P(A and B) = P(A) P(B)` | B says nothing about A |
| Total | `P(B) = P(B\|A) P(A) + P(B\|not A) P(not A)` | All the ways to reach B |
| Bayes | `P(A\|B) = P(B\|A) P(A) / P(B)` | Reverses a conditional |

### Bayes: why a good detector raises false alarms

A model detects motor faults. It catches 95% of the faults and raises a false alarm on 5% of healthy motors; 1% of motors are faulty. It raises an alarm: how likely is a fault?

```
P(fault | alarm) = 0.95 * 0.01 / (0.95 * 0.01 + 0.05 * 0.99)
                 = 0.0095 / 0.0590
                 = 16%
```

Five alarms out of six are false. Faults are so rare that 5% of the many healthy motors outnumber 95% of the few faulty ones. Ignoring this **base rate** is the most common mistake when a detector moves from a balanced dataset to the field.

Requiring a second alarm raises the probability to 78%, if the two errors are independent. Two readings taken 10 ms apart on the same motor are not.

### Expectation and variance

The **expectation** `E[X]` is the long-run average. The **variance** is the average squared distance to it, and the **standard deviation** its square root, in the same unit as `X`.

```
E[a X + b]   = a E[X] + b
Var(a X + b) = a² Var(X)
Var(X + Y)   = Var(X) + Var(Y)       if X and Y are independent
Var(mean of n independent samples) = Var(X) / n
```

The last line has consequences everywhere. Averaging 16 independent ADC readings divides the noise by 4, and a batch 4 times larger makes the gradient only 2 times less noisy (section 7).

### Distributions worth knowing

| Distribution | Models | Mean | Variance |
|---|---|---|---|
| Bernoulli(p) | One yes or no | `p` | `p(1-p)` |
| Binomial(n, p) | Number of yes in `n` tries | `np` | `np(1-p)` |
| Categorical | One class among several: the output of a softmax | | |
| Uniform(a, b) | Rounding error, random initialization | `(a+b)/2` | `(b-a)²/12` |
| Normal(μ, σ²) | Sums of many small effects, sensor noise | `μ` | `σ²` |
| Poisson(λ) | Events per interval: packets, failures | `λ` | `λ` |

For a **normal** distribution, 68% of the values fall within 1σ of the mean, 95% within 2σ and 99.7% within 3σ. Averages of many independent samples tend toward it whatever they started from (**central limit theorem**). Real sensor data often has more extreme values than it predicts: plot a histogram before trusting a 3σ threshold.

### From scores to probabilities

A classifier outputs raw scores, the **logits**. Two functions turn them into probabilities:

```
sigmoid(z)    = 1 / (1 + e^-z)            two classes
softmax(z)_i  = e^z_i / sum of all e^z_j  several classes

softmax([2, 1, 0]) = [0.67, 0.24, 0.09]
```

They are positive and add up to 1, which doesn't make them **calibrated**. A network that says 0.99 may be right only 85% of the time. Check on validation data before using the value as a threshold.

### Entropy and cross-entropy

**Entropy** measures uncertainty, and **cross-entropy** how badly a prediction `q` describes the truth `p`:

```
H(p)       = - sum p ln p
H(p, q)    = - sum p ln q
KL(p || q) = H(p, q) - H(p)      extra cost of believing q: 0 only if q = p
```

When the truth is a single class, cross-entropy reduces to **minus the log of the probability given to the right class**. This is the loss of nearly every classifier and language model:

| Probability given to the right class | Loss |
|---|---|
| 0.99 | 0.01 |
| 0.7 | 0.36 |
| 0.5 | 0.69 |
| 0.1 | 2.30 |
| 0.01 | 4.61 |

Being confidently wrong is expensive. It also gives a sanity check: an untrained classifier with `k` classes should start near `ln k`, so 2.30 for 10 classes. A very different first value points to a bug.

## 5. Statistics

Probability goes from a known model to the data. Statistics goes the other way: from limited data to a conclusion, with an idea of how wrong it may be.

### Describing data

For `[2, 4, 4, 4, 5, 5, 7, 9]`:

| Measure | Value | Notes |
|---|---|---|
| Mean | 5 | One outlier can drag it away |
| Median | 4.5 | Middle value, resists outliers |
| Variance, divided by `n` | 4 | NumPy's default |
| Variance, divided by `n - 1` | 4.57 | Estimate for the whole population: `np.var(x, ddof=1)` |
| Standard deviation | 2, or 2.14 with `n - 1` | pandas uses `n - 1` by default, NumPy `n` |

On a microcontroller, **Welford's algorithm** keeps a running mean and variance without storing the samples:

```c
static uint32_t n;
static float mean, m2;

void stats_update(float x)
{
    n++;
    float d = x - mean;
    mean += d / n;
    m2 += d * (x - mean);
}

float stats_variance(void) { return n > 1 ? m2 / (n - 1) : 0.0f; }
```

### Covariance and correlation

**Covariance** says whether two variables move together. **Correlation** is the same scaled to between -1 and 1. It has three limits: it only sees straight-line relations, a single outlier can create or hide it, and it doesn't show which variable causes the other, if either does.

### Standardization

Features with different scales slow training down (section 7) and distort distances and PCA. Standardizing gives each a mean of 0 and a standard deviation of 1:

```python
mu, sd = X_train.mean(axis=0), X_train.std(axis=0)
X_train = (X_train - mu) / sd
X_test  = (X_test - mu) / sd        # the training values, not the test ones
```

`mu` and `sd` are part of the model: the firmware has to apply exactly the same ones.

### Train, validation, test

| Set | Used to | Looked at |
|---|---|---|
| Training | Fit the weights | All the time |
| Validation | Choose the model, the learning rate, the threshold | Often |
| Test | Report the final result | Once |

**Leakage** is test information reaching the training. The result looks excellent and collapses in the field. The usual causes:
- Standardizing or selecting features on the whole dataset before splitting.
- Shuffling overlapping windows of one recording: neighbors end up on both sides. Split by recording, device or person.
- Training on the future of a time series. Split by date.
- Duplicates, or a column that gives the answer away.

### Metrics for rare events

The fault detector of section 4, on 10,000 motors of which 100 are faulty:

| | Alarm | No alarm |
|---|---|---|
| **Faulty** | 95 (true positives) | 5 (false negatives) |
| **Healthy** | 495 (false positives) | 9,405 (true negatives) |

| Metric | Formula | Value |
|---|---|---|
| Accuracy | `(TP + TN) / all` | 95% |
| Precision: are the alarms right? | `TP / (TP + FP)` | 16% |
| Recall: are the faults found? | `TP / (TP + FN)` | 95% |
| F1 | `2 TP / (2 TP + FP + FN)` | 0.28 |

A model that never raises an alarm has an accuracy of **99%**. With rare classes, look at precision and recall, and choose the threshold from what each kind of error costs.

### How sure are we?

A metric measured on a finite test set is an estimate. For an accuracy `a` on `n` independent samples:

```
standard error = sqrt(a (1 - a) / n)
95% interval   = a ± 1.96 * standard error
```

| Accuracy | Test samples | 95% interval |
|---|---|---|
| 92% | 200 | 88.2% to 95.8% |
| 92% | 2,000 | 90.8% to 93.2% |

With 200 samples, 92% against 94% proves nothing. The formula breaks down for small samples and for accuracies close to 0 or 100%.

The **bootstrap** works for any metric: resample the test set with replacement and see how much the result moves.

```python
rng = np.random.default_rng(0)
correct = (pred == y_test)                              # one True or False per sample
boot = rng.choice(correct, size=(2000, len(correct)), replace=True).mean(axis=1)
low, high = np.percentile(boot, [2.5, 97.5])
```

### Comparing two models

A **p-value** is the probability of a difference at least this large if the models were in fact equal. It is not the probability that they are equal.
- Compare both models on the same samples, and look at the ones where they disagree (McNemar's test).
- Train each one with several random seeds: the spread between seeds is often larger than the improvement.
- Trying many variants finds lucky ones: with 20 useless ideas tested at the 5% level, the chance that at least one looks good is `1 - 0.95^20 = 64%`.

## 6. Optimization

Training is an optimization problem: find the parameters `w` that minimize a loss `L(w)`, usually an average over the samples plus a penalty.

```
minimize   L(w) = (1/n) sum loss(f(x_i; w), y_i)  +  λ penalty(w)
```

### Choosing the loss

| Loss | Formula for one sample | Use | Behavior |
|---|---|---|---|
| MSE | `(p - y)²` | Regression | Outliers dominate. The best constant is the mean |
| MAE | `abs(p - y)` | Regression with outliers | The best constant is the median |
| Huber | Squared when small, linear when large | Regression with some outliers | A compromise between the two |
| Binary cross-entropy | `-[y ln p + (1-y) ln(1-p)]` | Yes or no | Punishes confident errors |
| Cross-entropy | `-ln p[right class]` | One class among several | The same |

These aren't arbitrary. **Maximum likelihood** picks the parameters that make the observed data most probable, and minimizing minus its logarithm gives MSE if the noise is normal, MAE if it follows a Laplace distribution, and cross-entropy for classes. Choosing a loss means choosing an assumption about the errors.

### The shape of the problem

A **convex** loss is bowl-shaped: any minimum found is the global one. Linear regression and logistic regression are convex. Neural networks are not, and have:
- **Local minima**, usually good enough in large networks.
- **Saddle points**, flat but not minimal, where training slows down.
- **Plateaus and ravines**, where the right step differs between directions.

Two derivatives describe a point. The **gradient** is zero at a minimum. The **Hessian**, the matrix of second derivatives, gives the curvature: all its eigenvalues are positive at a (non-degenerate) minimum, and their signs are mixed at a saddle.

### Conditioning, or why scaling matters

For the calibration problem with MSE, the Hessian is:

```
H = (2/n) [sum x²  sum x]   [7 3]
          [sum x   n    ] = [3 2]        eigenvalues 8.41 and 0.59
```

The bowl is 14 times more curved in one direction than in the other: a long, narrow valley. This ratio is the **condition number**, and a large one makes gradient descent slow.

Subtracting the mean, 1.5, from `x` is enough to fix it:

```
H = [2.5 0]
    [0   2]        condition number 1.25: an almost round bowl
```

Standardizing the inputs does this for every feature at once. Batch and layer normalization apply a similar idea inside the network.

### Overfitting and regularization

A model **underfits** when it's too simple: bad on the training data and on new data. It **overfits** when it memorizes: good on the training data only. Regularization trades some training error for less overfitting:

| Method | What it does | Effect |
|---|---|---|
| L2, weight decay | Adds `λ sum w²` | Shrinks all the weights |
| L1 | Adds `λ sum abs(w)` | Sets some weights to exactly 0: selects features |
| Early stopping | Stops when the validation loss rises | Free, use it by default |
| Dropout | Disables random neurons during training | Prevents them from relying on each other |
| More data, augmentation | Adds varied examples | Usually the most effective |

On the calibration problem with centered `x`, the sum of squared errors is lowest at `w = 9.8 / 5 = 1.96`. With an L2 penalty `λ = 1` it becomes `9.8 / (5 + 1) = 1.63`: pulled toward 0. Don't penalize the bias `b`, and choose `λ` on the validation set.

### Solving without gradient descent

- **Closed form:** least squares (section 2). Exact, and fast up to a few thousand features.
- **Newton's method:** `w = w - inv(H) @ gradient`. It uses the curvature, so it needs very few steps, but the Hessian of a million parameters has 10¹² entries.
- **No gradient:** grid search, random search, Bayesian optimization. Right for a handful of hyperparameters.

For anything larger: gradient descent.

## 7. Gradient descent

### The update rule

```
w = w - lr * gradient
```

Compute the gradient, take a small step downhill, repeat. The **learning rate** `lr` sets the size of the step.

On the calibration problem with MSE, the gradients are:

```
e = p - y                        error of each sample
dL/dw = 2 * mean(e * x)
dL/db = 2 * mean(e)
```

Starting from zero with `lr = 0.1`:

| Step | `w` | `b` | Loss | `dL/dw` | `dL/db` |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 20.81 | -16.9 | -8 |
| 1 | 1.69 | 0.80 | 0.541 | -2.67 | -1.33 |
| 2 | 1.957 | 0.933 | 0.025 | | |
| Limit | 1.96 | 1.06 | 0.008 | 0 | 0 |

```python
x = np.array([0., 1., 2., 3.])
y = np.array([1.1, 2.9, 5.1, 6.9])
w, b, lr = 0.0, 0.0, 0.1

for step in range(200):
    e = w * x + b - y
    w -= lr * 2 * np.mean(e * x)
    b -= lr * 2 * np.mean(e)
# w -> 1.96, b -> 1.06
```

The loss stops at 0.008, not at 0: a line can't go through these four points. And `w` is close after two steps while `b` takes dozens: this is the narrow valley of section 6.

### The learning rate

The most important setting. On a bowl of curvature `a`, each step multiplies the distance to the minimum by `1 - lr*a`:

| Learning rate | What happens |
|---|---|
| Far below `1/a` | Converges slowly |
| `1/a` | Lands on the minimum in one step |
| Between `1/a` and `2/a` | Jumps from side to side, still converges |
| Above `2/a` | **Diverges**: the loss grows until it becomes NaN |

The most curved direction sets the limit: `2 / 8.41 = 0.24` for the calibration problem. The flattest sets the duration. After centering `x`, the limit rises to `2 / 2.5 = 0.8` and both directions converge at about the same speed.

In practice, try powers of 10 (0.1, 0.01, 0.001), keep the largest one for which the loss falls steadily, then refine by factors of 3.

### Batch, stochastic, mini-batch

| Variant | Samples per step | Trade-off |
|---|---|---|
| Batch | All | Exact gradient, slow steps |
| Stochastic (SGD) | 1 | Very noisy, doesn't use the hardware well |
| **Mini-batch** | 16 to 512 | The standard, often just called SGD |

One **epoch** is one pass over the data: 50,000 samples in batches of 64 make 782 steps. The noise isn't only a defect, as it helps escape saddle points. Shuffle the data at every epoch, or the batches follow the order of the file.

Changing the batch size changes the best learning rate. A common starting point is to scale them together.

### Better optimizers

| Optimizer | Update | Idea |
|---|---|---|
| SGD | `w -= lr * g` | The baseline |
| Momentum | `v = 0.9 v + g`, then `w -= lr * v` | Builds up speed in consistent directions, cancels oscillations |
| RMSProp | `s = 0.9 s + 0.1 g²`, then `w -= lr * g / (sqrt(s) + ε)` | One step size per parameter |
| Adam | Momentum and RMSProp, with a correction for the first steps | Works with little tuning |
| **AdamW** | Adam, with weight decay applied separately | The usual default for transformers |

Adam in full:

```python
m = v = 0                      # one value per parameter in practice
for t in range(1, steps + 1):
    g = gradient(w)
    m = 0.9 * m + 0.1 * g                  # running mean of g
    v = 0.999 * v + 0.001 * g**2           # running mean of g squared
    m_hat = m / (1 - 0.9**t)               # both start at 0: compensate
    v_hat = v / (1 - 0.999**t)
    w = w - lr * m_hat / (np.sqrt(v_hat) + 1e-8)
```

Its step is about `lr` whatever the size of the gradient, which makes it tolerant of badly scaled problems. It keeps two extra values per parameter, so it needs three times the memory of the weights alone.

Starting points, to be tuned:

| Case | Optimizer | Learning rate |
|---|---|---|
| Not sure | AdamW | 1e-3 |
| Fine-tuning a transformer | AdamW | 1e-5 to 5e-5 |
| Convolutional network, time to tune | SGD, momentum 0.9 | 0.01 to 0.1, with a schedule |

### Schedules and clipping

- **Decay:** big steps at first, small ones to finish. Cosine decay is common: `lr = 0.5 * lr_max * (1 + cos(π t / T))`.
- **Warmup:** raise `lr` from 0 over the first few percent of the steps. Needed by most transformers.
- **Clipping:** if `norm(g)` exceeds a limit (often 1), scale `g` down to it. Protects against exploding gradients.

### Reading the loss curve

| Symptom | Likely cause | Try |
|---|---|---|
| Loss becomes NaN or explodes | `lr` too high, `ln(0)`, bad data | Divide `lr` by 10, look for NaN in the inputs, clip |
| Loss doesn't move | `lr` too low, wrong gradient, frozen layers | Check the gradient norms, multiply `lr` by 10 |
| Loss falls, then oscillates | `lr` too high for the end | Add decay |
| Training loss falls, validation loss rises | Overfitting | Early stopping, regularization, more data |
| Both stay high | Underfitting | Bigger model, better features, longer training |
| Validation far better than expected | Leakage (section 5) | Check the split |

The best first test for any training code is to **overfit one batch**. Train on 10 samples without regularization: the loss must go almost to 0. If it doesn't, the bug is in the code, not in the data or the settings.

## 8. Worked example: logistic regression from scratch

A fault detector for motors with two features, vibration and temperature, on synthetic data. It uses every section: matrices (2), the gradient `p - y` (3), cross-entropy (4), the split and the metrics (5), L2 (6), mini-batches (7).

```python
#!/usr/bin/env python3
# logreg.py: logistic regression with NumPy only, on synthetic sensor data
import numpy as np

rng = np.random.default_rng(0)

# Data: 900 healthy motors and 100 faulty ones. Columns: vibration (g), temperature (°C)
healthy = rng.normal([0.30, 45.0], [0.08, 4.0], size=(900, 2))
faulty  = rng.normal([0.50, 55.0], [0.12, 5.0], size=(100, 2))
X = np.vstack([healthy, faulty])
y = np.concatenate([np.zeros(900), np.ones(100)])

# Shuffle, then split 600 / 200 / 200
order = rng.permutation(len(X))
X, y = X[order], y[order]
X_train, X_val, X_test = X[:600], X[600:800], X[800:]
y_train, y_val, y_test = y[:600], y[600:800], y[800:]

# Standardize with the training statistics
mu, sd = X_train.mean(axis=0), X_train.std(axis=0)
X_train, X_val, X_test = [(A - mu) / sd for A in (X_train, X_val, X_test)]

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

def loss_and_grad(w, b, X, y, lam):
    z = X @ w + b                                       # (n,)
    loss = np.mean(np.logaddexp(0, z) - y * z)          # cross-entropy from the logits
    loss += 0.5 * lam * (w @ w)                         # L2
    e = sigmoid(z) - y                                  # dL/dz = p - y
    return loss, X.T @ e / len(y) + lam * w, e.mean()

# Mini-batch gradient descent
w, b = np.zeros(2), 0.0
lr, lam, batch = 0.1, 1e-3, 32
for epoch in range(50):
    order = rng.permutation(len(X_train))
    for i in range(0, len(order), batch):
        idx = order[i:i + batch]
        _, gw, gb = loss_and_grad(w, b, X_train[idx], y_train[idx], lam)
        w -= lr * gw
        b -= lr * gb
    if epoch % 10 == 0:
        print(epoch,
              loss_and_grad(w, b, X_train, y_train, 0)[0],
              loss_and_grad(w, b, X_val, y_val, 0)[0])

def precision_recall(X, y, threshold):
    alarm = sigmoid(X @ w + b) >= threshold
    tp = np.sum(alarm & (y == 1))
    fp = np.sum(alarm & (y == 0))
    fn = np.sum(~alarm & (y == 1))
    return tp / max(tp + fp, 1), tp / max(tp + fn, 1)

# Choose the threshold on validation, report on test once
for t in (0.2, 0.3, 0.5, 0.7):
    print("threshold", t, "precision, recall:", precision_recall(X_val, y_val, t))

print("test:", precision_recall(X_test, y_test, 0.3))
print("weights:", w, "bias:", b)
```

What to notice:
- **The loss starts at `ln 2 = 0.693`**, since weights of 0 give a probability of 0.5 everywhere. Anything else on the first batch is a bug.
- **The weights can be read.** The features are standardized, so a larger weight means a feature that counts more.
- **The test set is small:** about 20 faulty motors. Missing one more moves the recall by 5 points.

**Deploying it.** On a microcontroller, the whole model is a dot product. The sigmoid isn't needed either: `p >= 0.3` is the same test as `z >= ln(0.3 / 0.7) = -0.847`.

```c
/* mu, sd, w and b come from the training script */
bool motor_fault(float vibration, float temperature)
{
    float z = w[0] * (vibration   - mu[0]) / sd[0]
            + w[1] * (temperature - mu[1]) / sd[1]
            + b;
    return z >= -0.847f;
}
```

**To go further:** replace `gw` with `numeric_grad` (section 3) and compare, remove the standardization and watch the training struggle, or add momentum.

## 9. Numerical pitfalls

Math has infinite precision, and hardware doesn't:

| Type | Bytes | Decimal digits | Largest value |
|---|---|---|---|
| float64 | 8 | 15 to 16 | 1.8e308 |
| float32 | 4 | 7 | 3.4e38 |
| bfloat16 | 2 | 2 to 3 | 3.4e38 |
| float16 | 2 | 3 to 4 | 65,504 |
| int8 | 1 | | 127 |

| Pitfall | Example | Fix |
|---|---|---|
| Overflow in the softmax | `e^100` overflows float32 | Subtract the largest logit first: the result is the same |
| `ln(0)` | A probability rounds to 0: infinite loss | Compute the loss from the logits (`BCEWithLogitsLoss`, `CrossEntropyLoss` in PyTorch) |
| Softmax applied twice | PyTorch's `CrossEntropyLoss` already includes it | Give it the logits |
| Product of many probabilities | `0.1^400` underflows to 0 | Add the logarithms |
| Subtracting close numbers | Few correct digits left | Rewrite the formula, or use float64 |
| Comparing floats | `0.1 + 0.2 == 0.3` is false | `np.isclose(a, b)` |
| Division by a zero variance | A constant feature: NaN | Drop it, or add a small ε |

```python
def softmax(z):                                     # z: (n, k) logits
    z = z - z.max(axis=1, keepdims=True)
    e = np.exp(z)
    return e / e.sum(axis=1, keepdims=True)
```

**Quantization** stores weights as int8, four times smaller than float32, and runs on integer units or an NPU:

```
q = round(x / scale) + zero_point        x ≈ (q - zero_point) * scale
```

For weights between -1 and 1, `scale = 1/127` and the error is at most half a step, 0.004. One outlier at 10 forces `scale = 10/127`, and all the other weights lose precision: this is why tools use one scale per channel and clip extreme values. Sum the products in int32, because `127 * 127` already exceeds int8.

## 10. Cheat sheet

**Formulas:**

| Name | Formula |
|---|---|
| Dense layer | `Z = X @ W + b`, `(n, d) @ (d, k) -> (n, k)` |
| Its gradients | `dW = Xᵀ @ G`, `db = sum of G over rows`, `dX = G @ Wᵀ` |
| Least squares | `(Aᵀ A) w = Aᵀ y` |
| Chain rule | `dy/dx = dy/dg * dg/dx` |
| Bayes | `P(A\|B) = P(B\|A) P(A) / P(B)` |
| Softmax | `e^z_i / sum e^z_j` |
| Cross-entropy | `-ln p[right class]`, gradient on the logits `p - y` |
| Standardization | `(x - mean) / std`, from the training set |
| Standard error of an accuracy | `sqrt(a (1 - a) / n)` |
| Gradient descent | `w = w - lr * g` |

**Values to remember:**

| Value | Meaning |
|---|---|
| `ln 2 = 0.69`, `ln 10 = 2.30` | Loss of an untrained classifier with 2 and 10 classes |
| 0.25 | Largest slope of the sigmoid |
| 68, 95, 99.7% | Normal distribution within 1, 2, 3σ |
| `sqrt(n)` | Noise reduction from averaging `n` independent samples |
| 1e-3 | Adam's default learning rate |

**NumPy:**

| Task | Code |
|---|---|
| Solve `A w = y`, square | `np.linalg.solve(A, y)` |
| Least squares | `np.linalg.lstsq(A, y, rcond=None)[0]` |
| Eigenvalues, symmetric matrix | `np.linalg.eigh(S)` |
| SVD | `np.linalg.svd(X, full_matrices=False)` |
| Covariance of the columns | `np.cov(X, rowvar=False)` |
| Correlation of the columns | `np.corrcoef(X, rowvar=False)` |
| `ln(1 + e^z)` without overflow | `np.logaddexp(0, z)` |
| Reproducible random numbers | `rng = np.random.default_rng(0)` |

## References

Books, free online:

- Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong, *Mathematics for Machine Learning*: https://mml-book.github.io. The closest to this note, with the proofs.
- Stephen Boyd, Lieven Vandenberghe, *Introduction to Applied Linear Algebra*: https://web.stanford.edu/~boyd/vmls/
- Stephen Boyd, Lieven Vandenberghe, *Convex Optimization*: https://web.stanford.edu/~boyd/cvxbook/
- Gareth James, Daniela Witten, Trevor Hastie, Robert Tibshirani, *An Introduction to Statistical Learning*: https://www.statlearning.com
- Ian Goodfellow, Yoshua Bengio, Aaron Courville, *Deep Learning*: https://www.deeplearningbook.org. Chapters 2 to 4 and 8.

Videos and articles:

- 3Blue1Brown, *Essence of Linear Algebra*, *Essence of Calculus* and *Neural Networks*: https://www.3blue1brown.com
- Terence Parr, Jeremy Howard, *The Matrix Calculus You Need for Deep Learning*: https://explained.ai/matrix-calculus/

Papers and documentation:

- Diederik P. Kingma, Jimmy Ba, *Adam: A Method for Stochastic Optimization*: https://arxiv.org/abs/1412.6980
- Ilya Loshchilov, Frank Hutter, *Decoupled Weight Decay Regularization* (AdamW): https://arxiv.org/abs/1711.05101
- Atılım Güneş Baydin et al., *Automatic Differentiation in Machine Learning: a Survey*: https://arxiv.org/abs/1502.05767
- NumPy, *Linear algebra*: https://numpy.org/doc/stable/reference/routines.linalg.html

---

Version 1 · 2026-12-10
