## Overview
Visually impaired individuals often encounter significant challenges in navigating unmarked walkways and identifying potential hazards. We propose a computer vision solution designed to assist them in safely traversing walkways. This system will not only guide users along optimal paths but also detect and alert them to walkway imperfections, such as cracks or uneven surfaces, thereby enhancing their mobility and reducing the risk of injury.


## Table of Contents
- [Data](#Data)
- [Model](#Model)
- [Results](#results)
- [Testing](#testing)

---

## Data
**Data Preparation**

**Dataset Overview:**
The dataset consists of images along with corresponding severity scores. The goal is to train a regression model that can predict the severity score based on the input image.
- Input: Images of size (224, 224, 3)
- Output: Continuous severity score between 1 and 4

**Data Access:**
The dataset is stored on Google Drive and includes:
- Images: Located in drive/MyDrive/Regression/images (https://drive.google.com/file/d/1HRyw9rVqmZAtFZltg-mkSiNq1wv70_MC)
- Labels: Provided in drive/MyDrive/Regression/regression.csv (https://drive.google.com/file/d/1OAvPm76oOEwuGuxRaFyf69K0Dixc-qi-/view?usp=drivesdk)

<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/d0773134-74a7-45ed-a85f-3fe4a0db7ac4"></div>

---

## Model
**Environment Setup**
1.	Import Necessary Libraries:

   




2. Set Global Parameters::

   





