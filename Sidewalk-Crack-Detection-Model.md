## Overview
This Colab notebook demonstrates the training and deployment of a YOLOv11 model for detecting sidewalk damages, leveraging the PyTorch framework for efficient deep learning operations. The dataset, annotated using RoboFlow and exported in YOLOv11-compatible format, provides bounding box annotations for sidewalk damages. YOLOv11, built upon the ultralytics framework, utilizes weights pretrained on the ImageNet dataset, enabling the model to extract rich features through transfer learning. This approach significantly enhances performance even with a limited dataset, ensuring faster convergence and higher accuracy. Training involves minimizing losses such as box, class, and distribution focal loss (DFL), while key metrics like precision, recall, mAP@0.5, and mAP@0.5:0.95 are tracked for evaluation. Visualizations of training and validation trends, including losses and metrics, allow detailed performance analysis. Finally, the trained model is exported as a TensorFlow Lite (TFLite) format, making it deployable on edge devices for real-world applications.

Colab Link:  https://colab.research.google.com/drive/1Cb9Llzt7bQq8VVHtqeY7d_qerLkBOh6z?usp=sharing


## Table of Contents
- [Data](#Data)
- [Setup](#Setup)
- [Model](#Model)
- [Results](#Results)
- [Testing](#Testing)
- [Resources](#Resources) 
---

## Data

**Dataset Overview:**
The dataset consists of annotated images for object detection. The goal is to train a YOLOv11 model to identify specific objects in the images.
- Input: Images of sidewalk in various resolutions.
- Output: Bounding boxes with ‘damage’ label.

**Dataset Creation and Annotation:**
The dataset and annotations were created using RoboFlow, a tool for dataset generation and annotation. The dataset was exported in the YOLOv8-compatible format, ensuring seamless integration with YOLOv11.

**Data Access:**
The dataset is stored on Google Drive and includes:
- Training Images: Located in drive/MyDrive/sidewalkDetection/train/images.
- Training Labels: Located in drive/MyDrive/sidewalkDetection/train/labels.
- Validation Images: Located in drive/MyDrive/sidewalkDetection/valid/images.
- Validation Labels: Located in drive/MyDrive/sidewalkDetection/valid/labels.

**Dataset Configuration:**
The data.yaml file specifies paths to the dataset, the number of classes, and their names. It is created dynamically during setup.


---

## Setup
**Environment Setup*:*
Install and import necessary libraries:

- ultralytics: Provides the YOLOv11 framework, offering tools for training, evaluation, and deployment.

- os: Manages file paths.

- PyTorch: Powers YOLOv11’s training and inference pipelines, enabling efficient tensor operations and deep learning capabilities.

Define parameters such as dataset paths, batch size, and image size.

**Pretrained Model Initialization:**
YOLOv11 uses transfer learning with pre-trained weights (e.g., yolo11n.pt). These weights are trained on the ImageNet dataset, which contains over one million labeled images across 1,000 categories.

**Pretraining on ImageNet:**

- Feature Extraction: The backbone of YOLOv11 is pretrained on ImageNet to learn generalized features like edges, textures, and object shapes.

- Transfer Learning: Pretraining ensures faster convergence and higher accuracy when fine-tuned on specific datasets.

- Performance Boost: Parameters initialized with ImageNet weights result in more stable training and better detection accuracy, even with limited custom data.


---

## Model
**Training Configuration:**

Train the YOLOv11 model with custom hyperparameters:

- Epochs: Set to 200 for better convergence.

- Batch Size: Configured at 16 for optimal GPU utilization.

- Image Size: Resized to 640 px for uniformity.

**Model Training Process:**

The training process involves minimizing losses:

- Box Loss: Accuracy of bounding box predictions.

- Class Loss: Correctness of object classifications.

- Distribution Focal Loss (DFL): Alignment of bounding box distribution.

**Validation During Training:**

Evaluate the model on validation data after each epoch, measuring metrics such as:

- Precision

- Recall

- Mean Average Precision (mAP@0.5 and mAP@0.5:0.95)

## Results
**Metrics:**

The training process tracks and logs:

- Losses: For both training and validation datasets.

- Metrics: Precision, recall, and mAP values.

**Visualization:**

Graphs are plotted to analyze training progress:

- Training and validation losses across epochs.

- Precision, recall, and mAP improvements.

![image](https://github.com/user-attachments/assets/b608418a-60d5-496e-ad7d-3821363de651)


## Testing

**Saving the Trained Model:**

The final trained YOLOv11 model is saved in PyTorch format:

- Location: drive/MyDrive/yolov11_trained_model.pt.

**Inference on Images:**
Test the model on uploaded images to verify detection capabilities. Bounding boxes and labels are rendered on the test images.

Below are the results of the model predictions on  test images:
<div align="center"> 

<img src="https://github.com/user-attachments/assets/5edc2bc0-a99a-49b8-bf79-c6f0e86fe8c1" width="500" alt="Image 1">
<img src="https://github.com/user-attachments/assets/00c9e7c2-918d-45f0-a8d1-334046bd342c" width="500" alt="Image 2">
<img src="https://github.com/user-attachments/assets/574cb9d3-522b-4373-84f7-885d00040630" width="500" alt="Image 3">
<img src="https://github.com/user-attachments/assets/e1298f80-1113-46a2-b798-1c6f32c48e8f" width="500" alt="Image 5">
<img src="https://github.com/user-attachments/assets/494870ed-fe1c-49da-bad0-2826937eb328" width="500" alt="Image 4">
</div>


## Resources
- Data Access: https://app.roboflow.com/objectdetection-xkyum/sidewalk-guidance/3
- Training Code Colab: https://colab.research.google.com/drive/1Cb9Llzt7bQq8VVHtqeY7d_qerLkBOh6z?usp=sharing










   





