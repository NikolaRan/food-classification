# Food Classifier

Fine-tuned ResNet18 that recognises 34 dishes, with an in-browser demo.
**[Live demo](https://huggingface.co/spaces/nikolaran2001/food_classification)**

## Results
| Split | Loss* | Accuracy |
|---|---:|---:|
| Train (final epoch, augmented) | 0.2383 | 93.02% |
| Validation (best epoch) | 0.2979 | 90.59% |
| Test | 0.2939 | 91.24% |

![Plots](assets/plots.png)

*Class-weighted cross-entropy (square-root-softened weights).

## What I did
- Dataset: [Food Image Classification Dataset](https://www.kaggle.com/datasets/harishkumardatalab/food-image-classification-dataset), 34 classes, imbalanced (144 - 1548 images per class)
- Stratified 70/15/15 split; augmentation applied only to the training set
- Transfer learning with ResNet18, Adam, cosine LR schedule, best-epoch checkpointing
- Handled class imbalance with loss weighting; softening the weights improved macro precision without losing recall
- Exported to ONNX and deployed as a static Hugging Face Space (runs fully in the browser)

## Error analysis
- **Where it struggles.** The weakest classes by F1 on the test set were kulfi (0.81),
ice cream (0.84), taco (0.86), cheesecake (0.86), apple pie (0.87) and paani puri (0.87).
Kulfi and paani puri have only 32 and 22 test images.

![Confusion Matrix](assets/confusion_matrix.png)

- **What it confuses.** Chicken curry and kadai paneer are both
orange-red gravy in a bowl; the difference is the protein, which is hard to see from a photo.
Tacos and kaathi rolls can look similar depending on how they're presented, as can omelettes and butter naan. Similar shapes, colors, and camera angles can make these visually distinct dishes difficult to distinguish.

## Limitations
Only knows these 34 dishes; a photo of anything else gets its nearest guess.
