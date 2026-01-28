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