# Chapter 2 — Neural Network Basics

In Chapter 1 we said an LLM is "a neural network trained to predict the next token." That sentence hides almost everything interesting. This chapter unpacks what a neural network actually is, how learning happens, and what an "embedding" really is — all without losing the intuition.

## 2.1 The mental model: a chain of tunable knobs

Imagine a long machine with thousands of dials on it. You feed something in one end (a number, a word, an image), turn through the machine, and a number comes out the other end. Each dial slightly transforms what is passing through.

- Setting all dials randomly produces nonsense.
- Setting them carefully — through an automatic process called **training** — makes the machine produce useful output.
- The "machine" is just a recipe for combining inputs with the dial settings.

In a neural network, the dials are called **weights** (and **biases**), and the way they combine inputs is fixed by the network's **architecture**. Training is the process of finding good values for those dials.

## 2.2 The artificial neuron

The smallest building block is the **artificial neuron**, sometimes called a **unit**.

Mathematically, a neuron does this:

```
output = activation( w1*x1 + w2*x2 + ... + wn*xn + b )
```

- `x1..xn` are inputs (numbers).
- `w1..wn` are the neuron's weights — its dials.
- `b` is a bias — a constant offset.
- The result is a single number: a **weighted sum plus bias**.
- Then an **activation function** is applied to introduce non-linearity.

Why the activation function? If you stacked many neurons that just did weighted sums, the whole network would still be one giant linear function — you can't learn curves with straight lines. Activations bend the response curve so the network can fit complicated relationships.

Common activations:

- **ReLU**: `f(x) = max(0, x)`. Simple, fast, the workhorse of modern deep learning.
- **GELU**: a smoother variant; used in many transformer blocks.
- **Sigmoid**: `f(x) = 1 / (1 + e^-x)`. Squashes any number into (0,1). Common in older networks and in output layers when you want a probability.
- **Tanh**: `f(x) = tanh(x)`. Squashes into (-1, 1).
- **Softmax**: not really pointwise — it converts a vector of numbers into a probability distribution. Used to turn the model's final logits into probabilities over tokens / classes.

## 2.3 Layers and the network

A **layer** is a group of neurons that all see the same inputs. A typical fully connected layer takes an input vector of size `n` and produces an output vector of size `m` by computing `m` weighted sums with `m × n` weights (plus `m` biases).

```mermaid
flowchart LR
    x1["x1"] --> n1["neuron 1"]
    x2["x2"] --> n1
    x3["x3"] --> n1
    x1 --> n2["neuron 2"]
    x2 --> n2
    x3 --> n2
    x1 --> n3["neuron 3"]
    x2 --> n3
    x3 --> n3
    n1 --> y1["output 1"]
    n2 --> y2["output 2"]
    n3 --> y3["output 3"]
```

Stack multiple layers and you have a **deep network**:

```
input → Layer 1 → Layer 2 → ... → Layer N → output
```

Each layer's output is the next layer's input. Earlier layers tend to learn low-level features; later layers learn high-level ones. In a vision network, layer 1 might detect edges, layer 5 might detect faces. In a language network, early layers tend to capture syntax, later ones semantics.

## 2.4 Forward pass: how prediction happens

Given an input and a fully trained network, computing an output is called the **forward pass**. The math is just: at each layer, multiply by the weight matrix, add bias, apply activation, repeat.

In pseudocode:

```python
def forward(x, layers):
    a = x
    for layer in layers:
        z = layer.W @ a + layer.b      # linear combination
        a = activation(z)              # non-linear squash
    return a
```

For an LLM, the input `x` is a sequence of token IDs (after going through an embedding layer that we'll see in 2.7), and the output is a vector of scores, one per possible next token in the vocabulary.

## 2.5 Loss: measuring how wrong the network is

To train, we need a way to measure error. That's the **loss function**.

For classification (and for next-token prediction), the standard loss is **cross-entropy**:

```
L = - Σ y_true_i * log(y_pred_i)
```

In words: the model assigns a probability to each possible answer; the loss is the negative log probability it assigned to the true answer. If the true next token had probability 0.9, the loss is `-log(0.9) ≈ 0.105` — small. If it had probability 0.001, the loss is `-log(0.001) ≈ 6.9` — large.

For regression you'd use mean squared error. For LLM pretraining, it's almost always cross-entropy over tokens.

## 2.6 Gradient descent and backpropagation

We have a loss `L` that depends on all the weights. We want to make `L` small. The trick:

1. Compute the **gradient** of `L` with respect to every weight: `∂L/∂w`. This tells you, for each weight, "if I nudge you up a tiny bit, does the loss go up or down?"
2. Move every weight a tiny step in the direction that *decreases* the loss: `w := w - η * ∂L/∂w`, where `η` is the **learning rate**.
3. Repeat for many batches of data.

This is **gradient descent**. The "stochastic" version, **SGD**, uses a small random batch each step instead of the full dataset.

Computing those gradients across many layers efficiently is **backpropagation** — a careful application of the chain rule from calculus. Crucially, you don't need to derive the gradient of the whole network by hand; modern frameworks (PyTorch, JAX, TensorFlow) build a **computation graph** during the forward pass and automatically differentiate it.

In practice, plain SGD has been replaced by smarter optimizers:

- **Adam / AdamW**: keep running averages of past gradients to take more stable steps. Default for most LLM training.
- **Learning rate schedules**: warm up, then slowly decay. Helps stability and final quality.

## 2.7 Embeddings: turning tokens into vectors

A neural network can only work with numbers, but our text is made of tokens. We need to turn each token into a vector of numbers — and ideally, similar tokens should map to similar vectors.

Enter the **embedding layer**. It's just a big lookup table: a matrix of size `vocab_size × embedding_dim`. Each row is the vector for one token.

- Initially these vectors are random.
- Through training, the network nudges the vectors so that tokens used in similar contexts end up with similar vectors.

What does "similar" mean here? Geometrically. After training, you can do striking things:

```
embedding("king")   - embedding("man")
+ embedding("woman") ≈ embedding("queen")
```

This isn't magic — it's a *consequence* of the network needing to predict words in similar positions. The embedding space organizes itself.

Embeddings are also the foundation of **semantic search and RAG** (Chapter 10). If we can embed sentences or documents into vectors that capture meaning, we can find "what's similar to this query" by looking for nearby vectors.

## 2.8 Why deep networks generalize at all

Naively, a model with billions of parameters has way more knobs than data points. Classical statistical theory predicted this should overfit catastrophically — memorize training data, fail on anything new. In practice, large neural networks generalize remarkably well. Why?

Several factors contribute, and active research continues:

- **Implicit regularization** of SGD: gradient descent with noise tends to find "flat" minima that generalize better.
- **Architectural inductive biases**: convolutions assume spatial locality, attention assumes relevant context can be looked up — these biases match real-world data.
- **Sheer scale**: with enough data, "memorize then patch up" stops being a viable shortcut and the model has to find compressing patterns.
- **Double descent**: empirically, beyond a certain over-parameterization point, generalization improves rather than degrading.

Understanding why scale works is one of the most active areas of ML theory. For our purposes, the practical observation is enough: deep networks at scale work, and we can analyze them and use them.

## 2.9 Training in practice

A real training run looks roughly like this:

1. **Prepare data**: massive corpus, tokenized, batched, shuffled.
2. **Initialize weights**: small random numbers, with care (initialization schemes like He / Xavier matter for stability).
3. **Loop**:
   - Sample a batch.
   - Forward pass → compute loss.
   - Backpropagate → compute gradients.
   - Optimizer step → update weights.
   - Periodically: evaluate on a held-out validation set, log metrics, adjust learning rate, save a checkpoint.
4. **Stop** when validation loss stops improving (early stopping) or budget is exhausted.

For an LLM, "massive corpus" means trillions of tokens, "loop" means weeks or months on thousands of accelerators, and "save a checkpoint" means terabytes of weights. Chapter 4 covers training-specific concerns.

## 2.10 Hyperparameters, regularization, overfitting

Some knobs you choose, not learn:

- **Learning rate**: too high, training diverges; too low, training crawls.
- **Batch size**: bigger is more stable but uses more memory.
- **Number of layers / hidden size**: model capacity.
- **Weight decay**: a form of regularization that gently pulls weights toward zero.
- **Dropout**: randomly zeroes activations during training, forcing redundancy.

If a model fits training data perfectly but does poorly on new data, it has **overfit**. Diagnostics:

- Train loss low, validation loss high → overfit, regularize more or get more data.
- Both losses high → underfit, model needs more capacity or better features.
- Both losses low and close → healthy.

## 2.11 The "lottery ticket" perspective

A modern intuition: a giant network at initialization contains many small "subnetworks" by random chance, some of which happen to be configured almost-correctly for the task. Training amplifies the best ones and dampens the rest. This is a lens — not a formal proof — for thinking about why over-parameterized networks train at all and why pruning often works.

You don't need this view to use LLMs, but it's worth knowing the field is still actively explaining why these systems behave as they do.

## 2.12 What you should now hold in your head

- A neural network is a stack of layers; each layer is a matrix multiply plus an activation.
- Training adjusts the weights via gradient descent on a loss function.
- Backpropagation makes computing those gradients tractable.
- Embeddings map discrete tokens to dense vectors in which meaningful directions exist.
- Scale, data quality, and regularization choices are the difference between a network that learns and one that doesn't.

You now have the background to look inside a transformer — the architecture that powers nearly every modern LLM. That's [Chapter 3](03-transformer-architecture.md).
