# Leaf Disease Detection Using CNN

## Project Overview
This project uses a Convolutional Neural Network (CNN) to detect and classify plant leaf diseases from images. It identifies healthy and diseased leaves of pepper, potato, and tomato plants.

## Problem Statement
Plant diseases can affect crop quality and productivity. This project uses image classification to identify leaf diseases and support early disease detection.

## Objectives
- Detect plant diseases from leaf images.
- Classify images into 15 disease and healthy categories.
- Evaluate model performance using validation data.
- Apply CNN for automated plant disease classification.

## Technologies Used
- Python
- Google Colab
- TensorFlow / Keras
- CNN
- NumPy
- Matplotlib

## Dataset
The project uses the PlantVillage dataset containing images of pepper, potato, and tomato leaves.

**Dataset classes:** 15

**Dataset Google Drive link:**  
[Download PlantVillage Dataset](https://drive.google.com/drive/folders/1AGQccoFABc-aoMawunWxsRwSdvtD4Mn6?usp=sharing)

### Classes
- Pepper Bacterial Spot
- Pepper Healthy
- Potato Early Blight
- Potato Late Blight
- Potato Healthy
- Tomato Bacterial Spot
- Tomato Early Blight
- Tomato Late Blight
- Tomato Leaf Mold
- Tomato Septoria Leaf Spot
- Tomato Spider Mites
- Tomato Target Spot
- Tomato Yellow Leaf Curl Virus
- Tomato Mosaic Virus
- Tomato Healthy

## Model Performance
- Validation images: 4,128
- Validation accuracy: **94.67%**
- Weighted F1-score: **0.95**

## Project Workflow
1. Load the PlantVillage dataset.
2. Preprocess the leaf images.
3. Train the CNN model.
4. Evaluate the model using validation images.
5. Predict the disease from a leaf image.

## How to Run
1. Open `MLT_LEAF_DETECTION.ipynb` in Google Colab.
2. Download the dataset from the Google Drive link.
3. Upload the dataset to your Google Drive.
4. Set the dataset path in the notebook.
5. Run the notebook cells.
6. Upload a leaf image to test the prediction.

## Results
The trained CNN model achieved **94.67% validation accuracy** across 15 classes.

## Future Enhancements
- Include more crops and disease categories.
- Improve classification of difficult disease classes.
- Develop a web application for real-time disease prediction.

## Author
Kavana A  
B.Tech CSE
