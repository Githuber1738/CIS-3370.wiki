# Project Overview

## Course Context

This is the capstone project for **CIS 3370**, a course that builds an
intrusion-detection pipeline across the semester (starting with NSL-KDD,
then moving to CIC-IDS2017). The capstone reproduction project is worth
**45% of the course grade**.

## What We're Reproducing

We are reproducing selected results from:

> **xNIDS: Explaining Deep Learning-based Network Intrusion Detection
> Systems for Active Intrusion Responses**
> Wei et al., USENIX Security 2023
> https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng

Original authors' source code (used as our reference implementation):
https://github.com/CactiLab/code-xNIDS

## Why This Paper

xNIDS focuses on explaining deep learning-based network intrusion detection
systems so their outputs can support active intrusion response, rather than
treating the detector as a black box. It evaluates multiple existing
NIDS models and applies explanation methods on top of them.

## Scope of Our Reproduction

We are **not** attempting to reproduce the full xNIDS pipeline (all models +
all explanation methods). Our scope is narrowed to:

- **Model:** ODDS — an LSTM-based bot/DoS detector used in the paper
- **Dataset:** CIC-DoS2017
- **Goal:** Reproduce the detector's core performance results as a
  foundation; explanation-method components are out of scope unless time
  allows.

We are **not** doing the NSL-KDD-based stretch goals (RNN-IDS / AE-IDS) —
scope is deliberately limited to CIC-DoS2017 + ODDS (LSTM).

## Team

See [[Team and Roles]] for who's working on what.

## Current Status

See the Home page's "Quick Status" section, and each linked wiki page, for
where things stand.