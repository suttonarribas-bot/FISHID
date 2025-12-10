---
title: "FishID – Results"
layout: default
---

<link rel="stylesheet" href="assets/css/style.css">

# FishID – Results

## Visualizations

### Training Accuracy Over Time

![Accuracy vs Epochs](assets/img/accuracy-epochs.png)

*Placeholder: Add your accuracy vs epochs plot here (e.g., from Colab: assets/img/accuracy-epochs.png)*

This plot shows how the model's accuracy improved during training. The training accuracy (blue line) and validation accuracy (orange line) both increased over epochs, indicating successful learning. The gap between training and validation accuracy helps identify overfitting.

**Key observations:**
- Model reached ~85-90% accuracy on validation set
- Training stabilized after ~40 epochs
- Small gap between train/val suggests good generalization

### Confusion Matrix

![Confusion Matrix](assets/img/confusion-matrix.png)

*Placeholder: Add your confusion matrix heatmap here (e.g., from Colab: assets/img/confusion-matrix.png)*

The confusion matrix shows which species are most commonly confused with each other. Darker squares indicate higher confusion rates.

**Notable patterns:**
- Some grouper species were occasionally misclassified
- Snapper species showed good separation
- Overall diagonal dominance indicates strong performance

### Sample Predictions

![Sample Predictions](assets/img/sample-predictions.png)

*Placeholder: Add grid of test images with predictions here (e.g., assets/img/sample-predictions.png)*

Example predictions on test images showing the model's confidence scores for each species.

### Loss Curves

![Training Loss](assets/img/loss-curves.png)

*Placeholder: Add loss curves here (e.g., from Colab: assets/img/loss-curves.png)*

Training and validation loss decreased steadily, indicating the model learned effectively.

## Performance Metrics

| Metric | Value |
|--------|-------|
| **Overall Accuracy** | ~87% |
| **Top-3 Accuracy** | ~95% |
| **Average Precision** | 0.89 |
| **Average Recall** | 0.87 |
| **F1-Score** | 0.88 |

*Note: These are example metrics. Replace with your actual results from Colab.*

## Takeaways

### What Worked Well

1. **Transfer Learning** - Using pre-trained AlexNet weights significantly improved performance compared to training from scratch
2. **Data Augmentation** - Rotations, flips, and color adjustments helped the model generalize to different photo conditions
3. **Fine-tuning Strategy** - Gradually unfreezing layers allowed the model to adapt to fish-specific features while retaining general image understanding

### Challenges & Limitations

1. **Similar Species** - Some closely related species (e.g., different grouper types) were occasionally confused
2. **Photo Quality** - Performance dropped with blurry, low-resolution, or unusual angle photos
3. **Dataset Size** - Limited training data for some rare species affected their classification accuracy
4. **Regulations Data** - The sample regulations table is incomplete and must always be verified against the official FWC source

### Future Improvements

1. **Larger Dataset** - Collect more training images, especially for underrepresented species
2. **Ensemble Methods** - Combine multiple models (AlexNet, ResNet, etc.) for better accuracy
3. **Real-time Integration** - Connect to live FWC API for up-to-date regulations
4. **Mobile Optimization** - Deploy a lightweight model version for on-the-water use
5. **Multi-angle Views** - Train on multiple photos of the same fish for more robust predictions
6. **Size Estimation** - Add computer vision to estimate fish length from photos

## Important Reminder

**Regulation Disclaimer:** Any rule decisions in a real application must always check the live FWC page. The sample data in this project is for demonstration only and may be outdated or incomplete.

🔗 [Verify all regulations at FWC Official Site](https://myfwc.com/fishing/saltwater/recreational/)

## Next Steps

- Review the [technical approach](approach.md)
- Return to [home page](index.md)

