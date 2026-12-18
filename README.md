# Histopathologic Cancer Detection

A deep learning project to detect metastatic cancer in histopathological images using PyTorch.

## Dataset

[Kaggle Histopathologic Cancer Detection](https://www.kaggle.com/competitions/histopathologic-cancer-detection)

- Training images: 220,025
- Test images: 57,458
- Image size: 96 × 96 pixels
- Classification: Binary

## Models Implemented

- Custom Residual CNN with Multi-Head Self-Attention
- Pretrained EfficientNet-B0 with full fine-tuning

## Techniques Used

- Data augmentation and normalisation
- Binary cross-entropy with false-negative penalty
- AdamW optimiser
- ReduceLROnPlateau scheduler
- Early stopping and model checkpointing

## Validation Results

| Model | Accuracy | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|
| Residual Attention CNN | 95.64% | 95.71% | 0.9468 | 0.9910 |
| EfficientNet-B0 | **97.89%** | **97.75%** | **0.9741** | **0.9968** |

## Technologies Used

Python, PyTorch, Torchvision, NumPy, Pandas, Matplotlib and Scikit-learn.

## Conclusion

EfficientNet-B0 achieved the best validation performance and reduced false negatives by 47.5% compared with the custom CNN. It was selected for generating the final test predictions.

The results are based on patch-level validation.
