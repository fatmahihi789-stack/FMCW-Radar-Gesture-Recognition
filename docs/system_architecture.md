# System Architecture

## 1. Introduction

The proposed system uses FMCW radar and deep learning to recognize human gestures without physical contact.

## 2. Processing Pipeline

### 2.1 Radar Signal Acquisition
Acquire raw in-phase (I) and quadrature (Q) signals from the FMCW radar.

### 2.2 Signal Preprocessing
Prepare the acquired signals for digital processing.

### 2.3 Range-Doppler Processing
Apply Fast Fourier Transform operations to extract range and Doppler information.

### 2.4 Gesture Recognition
Use a Convolutional Neural Network to classify gesture patterns from the processed radar representations.

### 2.5 Model Optimization
Explore TensorRT FP16 optimization to improve inference efficiency.

### 2.6 Embedded Deployment
Target the NVIDIA Jetson Orin platform for embedded AI execution.

## 3. Development Status

This architecture represents the proposed system design. Individual stages will be implemented and validated progressively.
