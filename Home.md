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

## Section 4 – GUI
The GUI consists of a simple camera preview that gives bounding boxes on imperfections and best path in case of unmarked walkway. It gives users alerts whenever there is something hazardous ahead of them.

<div align="center">
  <img src="https://github.com/user-attachments/assets/64c7f878-21aa-41f4-adf0-ca173db82321" alt="Image" width="250" />
</div>

## References
[[1] C. Y. Koh, M. Ali and A. Hendawi, "CrackLens: Automated Sidewalk Crack Detection and Segmentation," in IEEE Transactions on Artificial Intelligence, doi: 10.1109/TAI.2024.3435608](https://ieeexplore.ieee.org/document/10618902)

[[2] H. Yuan et al., "Monocular Road Planar Parallax Estimation," in IEEE Transactions on Image Processing, vol. 32, pp. 3690-3701, 2023, doi: 10.1109/TIP.2023.3289323.](https://ieeexplore.ieee.org/document/10168751)







