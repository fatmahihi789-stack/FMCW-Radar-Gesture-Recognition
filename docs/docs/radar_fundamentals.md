# FMCW Radar Fundamentals

## 1. Introduction

Frequency-Modulated Continuous Wave (FMCW) radar is a sensing technology that transmits continuous electromagnetic waves whose frequency changes over time.

It can estimate the distance and relative velocity of objects by analyzing the received signals.

## 2. Operating Principle

The FMCW radar system works through three main operations:

1. Transmission of a frequency-modulated signal (chirp).
2. Reception of the signal reflected by an object.
3. Mixing the transmitted and received signals to obtain an intermediate-frequency (IF) signal.

## 3. Signal Processing

The acquired signal contains in-phase (I) and quadrature (Q) components.

Digital processing can extract useful information through:

- Range FFT: estimates target distance.
- Doppler FFT: estimates target radial velocity.
- Range-Doppler representation: combines distance and velocity information.

## 4. Application to Gesture Recognition

Human movements produce variations in the reflected radar signals.

These variations can be processed to identify patterns associated with different gestures.

## 5. Project Development

The next implementation stage will use simulated FMCW signals to explore the signal processing chain before working with real radar measurements.
