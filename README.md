# Performance Comparison of Brute-Force and ANN-Based Friend Recommendation on Social Graphs

This repository contains the code and experiments for the paper "Performance Comparison of Brute-Force and ANN-Based Friend Recommendation on Social Graphs".

## Abstract
This work empirically compares two architectural approaches for friend recommendation: a brute-force Multilayer Perceptron (MLP) and an optimized retrieval system using an Approximate Nearest Neighbor (ANN) index. Results show that the ANN-based method offers a speedup of several orders of magnitude (0.0003s vs 266s) while maintaining competitive accuracy (97.9%).

## Authors
- **Vaishnav Mankar** (vaishnav.mankar04@gmail.com)
- **Omkar Mutyalwar** (omkar.mutyalwar5@gmail.com)
- *Pune Institute of Computer Technology, Pune, India*

## Setup & Usage
1. Install dependencies:
   ```bash
   pip install pandas networkx numpy matplotlib node2vec annoy scikit-learn tensorflow
   ```
2. Run the Jupyter Notebook `stcf_finalnb_draft.ipynb` to reproduce the experiments.

## License
Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
