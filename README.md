# Introduction
Main goal is building a simulator for the data generating process.
```
Control signals ---> Data Simulator --> Data (New datapoints)

more in detail:

Control signals      -->  |                                                        | --> New datapoints
                          | Data simulator = statistical model = Generative model  |
Potential datapoints -->  |                                                        | --> Probability values
```

Roadmap and key challenges:
- Representation: how do we model the joint distribution of many random variables? -> need compact representation
- Learning: what is the right way to compare probability distributions?
- Inference: how do we invert the generation process (e.g., vision as inverse graphics)? -> unsupervised learning: recover high-level descriptions (features) from raw data.

Syllabus:
- Fully observed likelihood-based models: autoregressive, flow-based models.
- Latent variable models: variation learning, inference amortization, variational autoencoder.
- Implicit generative models: two sample tests, embeddings, f-divergences, generative adversarial networks.
- Energy based models
- Score-based diffusion generative models
- Algorithms, theory, applications.

Basic Discrete Distributions:
- Bernoulli distribution: (biased) coin flip.
- Categorial distribution: (biased) m-sided dice.

Generative models vs Discriminative:
Chain rule -> p(Y, X) = p(X | Y) p(Y) -> probability of the label Y times the probability of the features given the label. (generative)
Equivalently: p(Y, x) = P(Y | X) P(X) -> feature vector times the probability that that particular feature vector has label Y. (discriminative)

For the generative, we need to specify/learn both p(Y) and p(X | Y), then compute p(Y | X) via Bayes rule.
For the discriminative, it suffices to estimate just the conditional distribution p(Y | X) -> we never need to model/learn/use p(X)

For the discriminative model, assume that: p(Y = 1 | x;alpha) = f(x,alpha). Not representent as a table anymore. It's a parametrized function of x -> regression. Has to be between 0 and 1. Depends in some simple but reasonable way on x1, ..., xn. We can create a linear dependence, and then convert it to logistic function to ensure it goes [0,1].

Summary:
- Chain rule: every next probability takes into consideration ALL the previous ones.
- Bayes Net: assumes conditional independencies. For every next, it looks only one back, since it assumes the previous one carries all the previous probabilities.
- Neural Models: assumes specific functional form for the conditionals. So it calculates all probabilities based on layered-relationships. A sufficiently deep neural net can approximate any function.