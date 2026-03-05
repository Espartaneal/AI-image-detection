# AI-image-detection

This AI model classifies images from the CIFAR-10 dataset into 10 categories: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck.

## How to Use
Just follow these steps to run the notebook in your local IDE:
1. Install required libraries: `pip install -r requirements.txt`
2. Open the notebook: `jupyter notebook AIdetectionpytorch.ipynb`
3. Run all cells

## What It Does
The model is a Convolutional Neural Network (CNN) trained on 50,000 CIFAR-10 images. It can predict which category a new image belongs to with **69.41% accuracy**. After training, it shows sample predictions with actual vs predicted labels.

## Model Performance
- **Test Accuracy:** 69.41%
- **Training Epochs:** 10

### Model Architecture
- 2 Convolutional layers
- 2 Fully connected layers
- ReLU activations
- Max pooling

## Improving Accuracy
If you want to improve the accuracy, try these approaches (depending on your available memory):

- Increase epochs (currently set to 10)
- Add more convolutional layers
- Use data augmentation techniques
- Use a pretrained model like ResNet