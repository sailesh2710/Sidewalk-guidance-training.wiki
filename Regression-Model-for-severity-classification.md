## Overview
This regression training process involves building a machine learning model to predict continuous severity scores based on input images using TensorFlow and Keras. The dataset includes labeled images with severity scores, split into training, validation, and testing sets. Pre-trained models from TensorFlow Hub, specifically EfficientNet, were fine-tuned to suit the regression task. Key steps included data preprocessing, model definition, compilation with Mean Absolute Error (MAE) as the loss function, and training with appropriate callbacks for saving checkpoints and visualizing progress via TensorBoard. The model was evaluated using metrics like MAE and Mean Squared Error (MSE) on test data, complemented by visualizations such as scatter plots and confusion matrices for performance analysis. Finally, the trained model was saved in TensorFlow SavedModel format and converted to TensorFlow Lite for deployment, demonstrating a complete pipeline from data preparation to mobile-friendly model deployment.

**Colab Link:** https://colab.research.google.com/drive/1y_iAyRj3mr5zOUGOFFf-7yrJy6By0epR?usp=sharing


## Table of Contents
- [Data](#Data)
- [Model](#Model)
- [Results](#results)
- [Testing](#testing)
- [Resources](#Resources) 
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
1. Import Necessary Libraries
2. Set Global Parameters
3. Define Paths

<div align="center">![image](https://github.com/user-attachments/assets/925933d2-5d74-44fa-a071-be0f2ab7a456)</div>

**Data Loading and Preprocessing**
1. Load the CSV File
2. Split the Dataset
3. Load and Resize Images

<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/4722bca2-f878-4106-a7bf-4e919955170e"></div>


**Model Definition**

1. Select Pre-trained Model Handle:

2. Build the Model:

3. Load and Resize Images:

<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/6aedb132-3a0f-44c1-b936-686d6f1251b2"></div>



**Model Compilation**

<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/aee0ee93-843b-4f92-83f7-de7222265ecc"></div>



**Model Training**

<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/b96835b3-80bd-42e7-8320-aaaa02771e80"></div>


## Results
**Training Metrics**
- Loss: Mean Absolute Error (MAE)
- Metrics: MAE and Mean Squared Error (MSE)

<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/1a76bf4b-f95e-48ac-8dbc-41e696fd9b9f"></div>


**TensorBoard Visualizations**
Launch TensorBoard to visualize training progress:
<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/ca308682-3819-4349-bdef-0238a5868598"></div>



## Testing
**1.Testing and  Visualize Results:**
<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/af19c248-8b33-41b9-a8f1-119f56a1f963"></div>

**2.	Performance Metrics:**
- Mean Absolute Error (MAE): Indicates the average magnitude of errors in a set of predictions.
- Mean Squared Error (MSE): Measures the average squared difference between predictions and actual observations.

**3.	Visualizations:**
Scatter Plot of Predictions vs. Ground Truth
<div align="center"><img width="468" alt="image" src="https://github.com/user-attachments/assets/8f300321-78d0-4d97-9d59-06bd19e44364"></div>

**4. Results on Test Images:**
Below are the results of the model predictions on  test images:
<div align="center"> 
<img width="408" alt="image" src="https://github.com/user-attachments/assets/03db0ee9-00ab-402b-9177-06135005b120">
<img width="414" alt="image" src="https://github.com/user-attachments/assets/5b4a221c-122d-4b35-b4a8-28aae849ca8d">
<img width="421" alt="image" src="https://github.com/user-attachments/assets/2ed19a82-cf92-4b3c-a013-4fd4a6a33aaf">
<img width="414" alt="image" src="https://github.com/user-attachments/assets/079fed17-a38c-44c1-8245-3919e73c8920">
<img width="414" alt="image" src="https://github.com/user-attachments/assets/6a0fa787-9407-4d73-99e3-6f6e28829f2e">
<img width="285" alt="image" src="https://github.com/user-attachments/assets/f2e95411-97d9-4da0-a2b8-e3365732cdae">
<img width="414" alt="image" src="https://github.com/user-attachments/assets/be3081f7-2300-473d-834c-63d009216d49">
</div>


## Resources
- Data Access: [google drive link](https://drive.google.com/drive/folders/1fscKHKkgAWbEA6V4e83CzCkYstYza-Sv?usp=sharing)
- Training Code Repository: https://colab.research.google.com/drive/1y_iAyRj3mr5zOUGOFFf-7yrJy6By0epR?usp=sharing










   





