# AI-Programming-with-Python---Project-Pre-trained-Image-Classifier-to-Identify-Dog-Breeds
Pre-trained CNN image classifier (AlexNet, VGG, ResNet) evaluating dog breed identification accuracy and runtime for the AWS AI &amp; ML Scholarship / AI Programming with Python Nanodegree.

# Dog Breed Image Classifier

A Python project built for the **AWS AI & ML Scholarship Program — AI Programming with Python Nanodegree**. It uses pre-trained convolutional neural network (CNN) architectures (**AlexNet**, **VGG**, and **ResNet**) to classify images of dogs and non-dogs, identify dog breeds, and benchmark model accuracy and runtime.

## Overview

The application runs a batch of test images through a selected pre-trained PyTorch model, maps ImageNet predictions to dog breed labels using a reference breed list (`dognames.txt`), and calculates summary metrics across all images:

- **Dog vs. Non-Dog Classification Accuracy**
- **Dog Breed Classification Accuracy**
- **Percentage of Correctly Classified "Not-a-Dog" Images**
- **Percentage of Correctly Classified Dog Breeds**
- **Total Elapsed Runtime**

## Project Structure

```text
dog-breed-image-classifier/
├── check_images.py          # Main entry point and orchestration script
├── classifier.py            # Pre-trained CNN inference wrapper (AlexNet, VGG, ResNet)
├── get_input_args.py        # Command-line argument parser
├── get_pet_labels.py        # Extracts ground-truth labels from image filenames
├── classify_images.py       # Compares model predictions against ground-truth labels
├── adjust_results4_isadog.py# Flags whether labels and predictions represent dogs
├── calculates_results_stats.py# Computes accuracy percentages and summary statistics
├── print_results.py         # Prints formatted evaluation results and misclassifications
├── dognames.txt             # Valid dog breed names
├── pet_images/              # Sample test images (dogs and non-dogs)
└── run_models_batch.sh      # Batch script to benchmark AlexNet, VGG, and ResNet
```

## Setup & Usage

**Clone the repository**
   ```bash
   git clone [https://github.com/hasiniliyanawadu/AI-Programming-with-Python---Project-Pre-trained-Image-Classifier-to-Identify-Dog-Breeds.git](https://github.com/hasiniliyanawadu/AI-Programming-with-Python---Project-Pre-trained-Image-Classifier-to-Identify-Dog-Breeds.git)
   cd AI-Programming-with-Python---Project-Pre-trained-Image-Classifier-to-Identify-Dog-Breeds
   ```

1. Install dependencies
Ensure Python 3 along with torch, torchvision, and Pillow are installed:
