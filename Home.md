# CS 663: Computer Vision, Fall 2024 
## Project 2 - Proposal
## Group 5

## Title: Real-time Guided assistance using computer vision for visually impaired persons.

## Section 1 - Goal statement
Visually impaired individuals often encounter significant challenges in navigating unmarked walkways and identifying potential hazards. We propose a computer vision solution designed to assist them in safely traversing walkways. This system will not only guide users along optimal paths but also detect and alert them to walkway imperfections, such as cracks or uneven surfaces, thereby enhancing their mobility and reducing the risk of injury.
<div align="center">
  <img src="https://github.com/user-attachments/assets/d342374e-9125-4170-b760-95401c83a18c" alt="Image" width="800" />
</div>


## Section 2 - Development Platform and Target AVD and Device for testing
The project will target Android API Level 34 (Android 14), which was released in October 2023. We will be using Android Studio version 2024.1.1 (Koala) and OpenCV version 4.10.0 for development. Testing will be conducted on a Google Pixel 6 device.

## Section 3 - Algorithms
### 3.1 Parts
The project is divided into two parts:
1.	Detection of Surface Irregularities: This part focuses on identifying cracks and uneven surfaces that could pose hazards to pedestrians.
2.	Navigation in Unmarked Streets: This component addresses the challenge of navigating through areas that lack clearly marked walkways.
We combine different algorithms to target different tasks, the first part is a detection task whereas the second part is more of a segmentation task.

### 3.2 Detection of Surface Irregularities
We propose a combination of YOLOv3 Mini, known for its speed and high accuracy in detecting larger imperfections such as significant cracks and potholes on sidewalks, alongside a Vision Transformer integrated into a cracklens-like detection framework <b>[1]</b> incorporating depth estimation <b>[2]</b>. This combination will enhance our ability to identify complex and overgrown cracks on walkways.

### 3.3 Navigation in Unmarked Streets
We employ a technique that combines Deep Convolutional Neural Networks (CNNs) with a color line model-based prior within a Conditional Random Field (CRF) framework. This approach aims to improve the accuracy of detecting and navigating through unmarked street environments.

## Section 4 - Pipleline
<div align="center">
  <img src="https://github.com/user-attachments/assets/b6534519-c735-4140-83bc-cb8d67e4af94" alt="Image" width="1050" />
</div>

The image shows a pipeline that uses a combination of object detection, regression, and large language models (LLMs) to process and interpret sidewalk damage.

1.	Detection (YOLO v3/v5):
	•	The first stage involves detecting a crack or damage on a sidewalk using a YOLO (You Only Look Once) object detection model (versions v3 or v5). In the image, YOLO detects and highlights the crack with a green bounding box.
2.	Regression (Vision Transformer - ViT):
	•	The second stage applies a Vision Transformer (ViT) model to the detected region. ViT performs regression, assessing the severity of the crack or damage. In the example, the crack is labeled with a severity score (0.9), indicating a significant level of damage.
3.	LLM (Large Language Model):
	•	The third stage involves feeding the subimages (ordered by severity) into a large language model. The LLM interprets the results and provides a human-readable suggestion or instruction. In this case, it generates a message like:
	•	“Major crack ahead in the middle, please walk along the left of the sidewalk.”

This pipeline could be used in real-time applications to identify and assess hazards (e.g., damaged sidewalks) and guide pedestrians or other agents with actionable advice.

## Section 5 - Architecture
<div align="center">
  <img src="https://github.com/user-attachments/assets/12f6239a-99d2-461a-b397-3efb38424fa8" alt="Image" width="550" />
</div>

This architecture showcases a Vision Transformer (ViT) for classifying sidewalk damage severity:

1.	Input Image: The image is split into small patches.
2.	Patch + Position Embedding: Each patch is flattened and embedded with positional information, including a learnable class token.
3.	Linear Projection: Patches are projected into a vector space.
4.	Transformer Encoder: Processes the patches using self-attention to capture global relationships.
5.	MLP Head: Outputs the severity level (low, medium, high) from the class token.
6.	LLM: The severity level is passed to an LLM to generate actionable feedback (e.g., walking advice).

In essence, the ViT classifies the severity of detected damage, which is then interpreted by the LLM to produce user guidance.


## Section 6 – GUI
The GUI consists of a simple camera preview that gives bounding boxes on imperfections and best path in case of unmarked walkway. It gives users alerts whenever there is something hazardous ahead of them.

<div align="center">
  <img src="https://github.com/user-attachments/assets/64c7f878-21aa-41f4-adf0-ca173db82321" alt="Image" width="250" />
</div>

## References
[[1] C. Y. Koh, M. Ali and A. Hendawi, "CrackLens: Automated Sidewalk Crack Detection and Segmentation," in IEEE Transactions on Artificial Intelligence, doi: 10.1109/TAI.2024.3435608](https://ieeexplore.ieee.org/document/10618902)

[[2] H. Yuan et al., "Monocular Road Planar Parallax Estimation," in IEEE Transactions on Image Processing, vol. 32, pp. 3690-3701, 2023, doi: 10.1109/TIP.2023.3289323.](https://ieeexplore.ieee.org/document/10168751)







