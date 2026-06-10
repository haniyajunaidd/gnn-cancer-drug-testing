# GNN Cancer Drug Sensitivity Prediction

A Graph Neural Network (GNN) model to predict cancer drug 
sensitivity (pIC50) from molecular structure, built using 
PyTorch Geometric and RDKit.

## What This Does
Represents drug molecules as graphs (atoms=nodes, bonds=edges) 
and trains a 3-layer Graph Convolutional Network to predict 
pIC50 values — a measure of drug potency against cancer cell lines.

## Architecture
- 3 Graph Convolutional (GCN) layers
- Batch normalisation + dropout
- Global mean pooling
- 2 fully connected layers
- MSE loss, Adam optimiser

## Dataset
GDSC-style dataset (30 compounds) with experimentally-derived 
IC50 values against cancer cell lines.
Inspired by: Genomics of Drug Sensitivity in Cancer (GDSC) database.

## Results
Test R2 score = 0.522

## Tools
Python | PyTorch | PyTorch Geometric | RDKit | NumPy | Matplotlib

## Relevance
Directly mirrors GNN-based phenotypic virtual screening 
architectures used in computational drug discovery research.

## Author
Haniya Junaid | github.com/haniyajuanidd
