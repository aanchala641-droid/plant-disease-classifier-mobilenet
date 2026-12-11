# Plant Disease Classifier (MobileNetV2)

Classifies leaf photos into 38 plant disease and healthy classes using transfer learning.

## Dataset
PlantVillage (43,456 train / 10,849 test images, 38 classes). I trained on an 8,000-image subset and tested on 2,000 images.

## Approach
1. Trained only the final layer of a pretrained MobileNetV2.
2. Unfroze all layers and fine-tuned with a lower learning rate (1e-4).

## Results
| Model | Test accuracy |
|---|---|
| MobileNetV2, final layer only | 92.95% |
| MobileNetV2, fully fine-tuned | **98.65%** |

## Error analysis
27 of 2,000 test images were misclassified. Most errors were visually similar diseases (corn Northern Leaf Blight vs Gray Leaf Spot, grape Black Rot vs Esca) or the same disease on different crops (potato vs tomato Late Blight).

## Tech
Python, PyTorch, torchvision, Hugging Face Datasets, Google Colab (T4 GPU)

## Limitation
PlantVillage photos have clean backgrounds, so accuracy on real field photos will likely be lower.
