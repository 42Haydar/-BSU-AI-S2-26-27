# Fashion-MNIST Corruption Robustness

**Module:** CPU5006 Artificial Intelligence  
**Assessment:** S2 Machine Learning Scientific Paper

## Research Question
Does training an AI on rotated images make it better at recognizing clothes that have static noise compared to an AI trained only on normal, clean images?

## Project Overview
This project investigates the robustness of Convolutional Neural Networks (CNNs) against image corruption. 
Two models are trained and compared:
1. **Baseline Model:** Trained on clean, unaltered Fashion-MNIST images.
2. **Augmented Model:** Trained on images that have been randomly rotated (up to 15 degrees).

Both models are then tested on a clean test set and a corrupted test set (with added noise) to measure the drop in accuracy.

