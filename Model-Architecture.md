# Model Architecture

## Overview

Our project focuses on reproducing the ODDS LSTM-based intrusion detection model described in the xNIDS research paper. The goal is to use deep learning to identify suspicious network traffic and distinguish between normal activity and potential attacks.

## LSTM Model

LSTM stands for Long Short-Term Memory. It is a type of recurrent neural network (RNN) that can learn patterns from sequences of data.

LSTM models are useful for intrusion detection because network traffic can contain patterns that develop over time.

Our planned model workflow includes:

1. **Input Layer:** Receives the processed network traffic data from the CIC-DoS2017 dataset.
2. **LSTM Layers:** Learn patterns from the network traffic features.
3. **Output Layer:** Produces predictions that can be used to classify network traffic.
4. **Evaluation:** Compares predictions with the actual labels to measure performance.

The exact layer sizes, sequence structure, and model settings will be documented after we finish reviewing and implementing the architecture.

## Current Progress

Our team is currently working on preparing the dataset and setting up the Python code needed to implement the model.

Once the dataset is prepared, we plan to build the LSTM model, train it, and evaluate its ability to identify network intrusions.

## Next Steps

- Finish preparing the CIC-DoS2017 dataset.
- Complete the Python preprocessing code.
- Implement the model architecture.
- Train and test the model.
- Document the final architecture and model settings.