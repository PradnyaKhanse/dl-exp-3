# CNN with Real-World Constraints

## Deep Learning Lab - Experiment 3

### Aim
To design and train a Convolutional Neural Network (CNN) on the CIFAR-10 dataset while handling real-world constraints such as overfitting, limited data variability, and class imbalance using data augmentation and performance tuning techniques.

## Dataset
- **Dataset:** CIFAR-10
- **Training Images:** 50,000
- **Testing Images:** 10,000
- **Image Size:** 32 × 32 × 3
- **Classes:** 10 (Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck)

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-Learn
- Google Colab

## Features
- Data Normalization
- Data Augmentation
- Batch Normalization
- Dropout
- Class Weighting
- CNN-based Image Classification

## Project Workflow
1. Load the CIFAR-10 dataset.
2. Normalize image pixel values.
3. Compute class weights.
4. Apply data augmentation.
5. Build a CNN model.
6. Train the model.
7. Evaluate model performance.
8. Visualize accuracy and loss graphs.

## Results
- Successfully trained a CNN on the CIFAR-10 dataset.
- Applied data augmentation to reduce overfitting.
- Improved model generalization.
- Achieved approximately **80–81% test accuracy**.

## Repository Contents
```
cnn-real-world-constraints/
├── notebooks/
│   └── cnn_cifar10.ipynb
├── models/
├── images/
├── README.md
└── requirements.txt
```

## Author
**Pradnya Suresh Khanse**
