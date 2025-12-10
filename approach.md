---
title: "FishID – Technical Approach"
layout: default
---

<link rel="stylesheet" href="assets/css/style.css">

# FishID – Technical Approach

## Overview

FishID uses **AlexNet**, a deep convolutional neural network, to classify fish species from photographs. The model was trained on a dataset of fish images and fine-tuned for Florida saltwater species.

## AlexNet Architecture

AlexNet is a classic deep learning architecture that won the ImageNet competition in 2012. It consists of:

### Input Layer
- **Size:** 224×224 RGB images
- **Preprocessing:** Images are resized and normalized

### Convolutional Layers
AlexNet uses multiple convolutional layers with ReLU activation:

```
Input (224×224×3)
    ↓
Conv1 → MaxPool → Local Response Normalization
    ↓
Conv2 → MaxPool → Local Response Normalization
    ↓
Conv3
    ↓
Conv4
    ↓
Conv5 → MaxPool
    ↓
FC1 (4096 units) → Dropout
    ↓
FC2 (4096 units) → Dropout
    ↓
FC3 (Output: N species classes)
    ↓
Softmax → Class Probabilities
```

### Key Components

1. **Convolutional Layers** - Extract features from images (edges, textures, patterns)
2. **Max Pooling** - Reduces spatial dimensions, provides translation invariance
3. **Fully Connected Layers** - Combine features for final classification
4. **Dropout** - Prevents overfitting during training
5. **Softmax** - Outputs probability distribution over species classes

## Data

### Fish Images
- Training dataset of fish photographs
- Multiple angles and lighting conditions per species
- Augmented with rotations, flips, and color adjustments

### Regulations Data
The regulations lookup uses a CSV table (`data/fwc_sample_regs.csv`) that maps species names to:
- Minimum size limits (inches)
- Maximum size limits (if applicable)
- Bag limits (number of fish per person)
- Seasonal restrictions
- Source URL (always points to FWC official page)

**Note:** The regulations table is a small sample for demonstration. Real applications must query the official FWC website for current, complete regulations.

## Training Process

### Preprocessing
1. Resize all images to 224×224 pixels
2. Normalize pixel values to [0, 1] or standardize using ImageNet statistics
3. Apply data augmentation:
   - Random horizontal flips
   - Random rotations (±15 degrees)
   - Brightness/contrast adjustments

### Loss Function
- **Cross-Entropy Loss** - Standard for multi-class classification
- Measures difference between predicted probabilities and true labels

### Optimizer
- **SGD (Stochastic Gradient Descent)** or **Adam**
- Learning rate: 0.001 (with decay schedule)
- Momentum: 0.9 (for SGD)

### Training Configuration
- **Epochs:** 50-100 (depending on dataset size)
- **Batch Size:** 32-64 images
- **Transfer Learning:** Pre-trained on ImageNet, fine-tuned on fish dataset
- **Validation Split:** 20% of data held out for validation

### Transfer Learning Strategy
1. Load pre-trained AlexNet weights (trained on ImageNet)
2. Replace final fully connected layer for N fish species
3. Freeze early layers, fine-tune later layers
4. Gradually unfreeze more layers as training progresses

## Model Architecture Diagram

```
┌─────────────────────────────────────────┐
│         Input Image (224×224×3)        │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────▼─────────┐
        │  Conv + Pool (×2) │  Feature Extraction
        └─────────┬─────────┘
                  │
        ┌─────────▼─────────┐
        │  Conv Layers (×3) │  Deep Features
        └─────────┬─────────┘
                  │
        ┌─────────▼─────────┐
        │  Fully Connected  │  Classification
        │  + Dropout        │
        └─────────┬─────────┘
                  │
        ┌─────────▼─────────┐
        │   Softmax Output   │  Species Probabilities
        └───────────────────┘
```

## Integration with Regulations

After classification, the model output (species name) is matched against the regulations table:

```python
# Pseudocode
species = model.predict(image)
regulations = lookup_regulations(species, fwc_sample_regs.csv)
display_rules(regulations)
```

The system always includes a disclaimer and link to the official FWC page for verification.

## Next Steps

- View [results and visualizations](results.md) from training
- Return to [home page](index.md)

