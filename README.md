# FMCW Radar-Based Contactless Gesture Recognition Using Deep Learning

![Project Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![AI](https://img.shields.io/badge/AI-Deep%20Learning-purple)
![Platform](https://img.shields.io/badge/Platform-NVIDIA%20Jetson%20Orin-green)

## Overview

This project focuses on developing an intelligent contactless gesture recognition system based on Frequency-Modulated Continuous Wave (FMCW) radar and deep learning.

The system aims to recognize human gestures by processing radar signals without requiring cameras or physical contact.

It combines digital signal processing, computer vision-inspired feature representations, deep learning and embedded AI deployment.

## Project Objectives

- Process raw FMCW radar I/Q signals.
- Apply two-dimensional Fast Fourier Transform (2D-FFT).
- Generate Range-Doppler representations.
- Develop a Convolutional Neural Network (CNN) for gesture classification.
- Explore real-time inference optimization using TensorRT.
- Deploy the processing pipeline on NVIDIA Jetson Orin.

## Proposed Architecture

The system is organized into six main stages:

1. Radar signal acquisition.
2. I/Q signal preprocessing.
3. Range-Doppler transformation.
4. CNN-based gesture recognition.
5. Model optimization using TensorRT FP16.
6. Embedded deployment on NVIDIA Jetson Orin.

## Technologies

| Category | Technologies |
|---|---|
| Programming | Python, C/C++ |
| Signal Processing | NumPy, SciPy, 2D-FFT |
| Deep Learning | CNN, PyTorch |
| Optimization | TensorRT, FP16 |
| Embedded AI | NVIDIA Jetson Orin |

## Repository Structure

The repository will progressively contain:

- `docs/` — Technical documentation and architecture.
- `signal_processing/` — Radar signal processing implementations.
- `data/` — Dataset information and preparation.
- `models/` — Deep learning architectures.
- `experiments/` — Experimental evaluations.
- `deployment/` — Embedded deployment documentation.

## Current Progress

**Phase 1: Project definition and architecture**

- [x] Project objectives defined.
- [x] Initial system architecture established.
- [ ] Radar data acquisition.
- [ ] Signal preprocessing implementation.
- [ ] Range-Doppler map generation.
- [ ] CNN development and evaluation.
- [ ] Jetson Orin deployment.

## Future Work

The next development stages will focus on implementing the radar signal processing pipeline, preparing gesture datasets, training the recognition model and evaluating its performance on embedded hardware.

## Project Status

This project is currently under development. Technical implementations, experiments and results will be documented progressively.
