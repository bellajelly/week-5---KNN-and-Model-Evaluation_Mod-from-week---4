Part A: Introduction
Classifying Neuronal Identity through Firing Signatures

Project Overview
In computational neuroscience, identifying cell types is a fundamental challenge. Neurons are often classified by their electrophysiological signatures—the specific way they "fire" action potentials. Different types of neurons (e.g., fast-spiking inhibitory interneurons vs. regular-spiking excitatory pyramidal cells) exhibit distinct patterns in their firing rates, action potential widths, and after-hyperpolarization (AHP) levels. 

The Role of K-Nearest Neighbors(KNN)
The KNN algorithm is an instance-based learning method perfectly suited for this classification task. It operates on the principle of feature space proximity: if a "mystery" neuron's firing properties (like its inter-spike interval and peak amplitude) are mathematically close to a cluster of known excitatory neurons, the algorithm assigns it to that group.In this assignment, we use KNN to:Map Feature Space: Visualize how electrophysiological properties cluster by cell type.Optimize Hyperparameters: Determine how many "neighbors" ($K$) provide the most stable classification without overfitting to noise in the recordings.Validate Preprocessing: Explore how Z-score normalization (Scaling) prevents high-magnitude features (like a 100Hz firing rate) from biasedly outweighing lower-magnitude features (like a 0.5ms spike width).

The Dataset
For this simulation, we analyze a dataset of neuronal firing features where each "sample" represents a single recorded neuron and each "feature" represents a specific measurement derived from its spike train. Our goal is to achieve high classification accuracy, ensuring that our model can reliably distinguish between different functional classes of neurons.
