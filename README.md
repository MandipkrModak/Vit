Vision Transformer (ViT) on MNIST

This repository contains a PyTorch implementation of Vision Transformer (ViT) trained on the MNIST dataset.
The model divides each image into patches, embeds them, and processes them using Transformer encoders to perform digit classification.

🚀 Features

Implementation of Patch Embedding using Conv2D

Transformer Encoder blocks with Multi-Head Attention

Learnable [CLS] token and positional embeddings

MLP Head for final classification

Training and evaluation on MNIST

Visualization of dataset samples

📂 Repository Structure
ViT.ipynb        


📊 Dataset

MNIST dataset is automatically downloaded via torchvision.datasets.MNIST.

It contains 60,000 training and 10,000 testing grayscale digit images (28×28).

🏗️ Model Architecture

Patch Size: 7x7 (each image → 16 patches)

Embedding Dimension: 20

Transformer Blocks: 4

Attention Heads: 4

MLP Hidden Size: 64

Number of Classes: 10 (MNIST digits)

▶️ Training

Run the notebook (ViT.ipynb) to train the model.
Training loop includes loss and accuracy monitoring per epoch.


📈 Results

After training, the model achieves around 97% accuracy on MNIST test images .

🔍 Visualization

At the end of training, the notebook displays a grid of MNIST samples with their labels:

💡 To Do

 Improve training accuracy with larger embedding dimensions

 Add support for CIFAR-10 and other datasets

 Implement data augmentation

🧑‍💻 Author

Developed by [Your Name]
