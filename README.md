# Analysis and reproduction of the FALKON algorithm - KTH SF2935 OVN1 Project HT26

## Overview

FALKON is a kernel method designed to reduce the computational cost of Kernel Ridge Regression while maintaining its statistical accuracy.

This project reproduces the algorithm on the MillionSongs dataset and compares the obtained results with those of the original paper. The effect of varying the number of Nyström centers is then investigated, with a focus on time complexity.

## Reference

Alessandro Rudi, Luigi Carratino, and Lorenzo Rosasco. "FALKON: An Optimal Large Scale Kernel Method." NeurIPS, 2017, pp. 3888–3898.

[Paper – arXiv:1705.10958](https://arxiv.org/abs/1705.10958)

[Original MATLAB implementation](https://github.com/LCSL/FALKON_paper)

Thierry Bertin-Mahieux, Daniel P. W. Ellis, Brian Whitman, and Paul Lamere. The million song dataset. In ISMIR, 2011.

[YearPredictionMSD (subset of MillionSongs dataset)](https://archive.ics.uci.edu/dataset/203/yearpredictionmsd)
