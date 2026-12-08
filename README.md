# Leaf Disease Detection Using Deep Learning

## Project Overview
This project classifies plant leaf images into healthy and diseased categories using a deep learning model (MobileNetV2 transfer learning, fine-tuned on leaf images). It covers pepper, potato, and tomato leaves (15 classes) and includes a small web app to test predictions.

## Problem Statement
Plant diseases reduce crop quality and yield. Automated image classification can support early detection of leaf diseases.

## Objectives
- Detect plant diseases from leaf images.
- Classify images into 15 disease and healthy categories.
- Evaluate the model on a held-out test set.
- Provide a simple web interface to upload a leaf and get a prediction.

## Technologies Used
- Python, Google Colab
- TensorFlow / Keras (MobileNetV2 transfer learning)
- scikit-learn, NumPy, Matplotlib, Seaborn
- FastAPI (backend) and React + Vite (frontend)
- PyTorch / torchvision (MobileNetV3-Small leaf vs non-leaf detector)

## Dataset
PlantVillage dataset (15-class version: pepper, potato and tomato leaves), about 20,640 images.

Dataset link: https://www.kaggle.com/datasets/arjuntejaswi/plant-village

Split used for training: 70% train, 15% validation, 15% test (per class).

## Classes
- Pepper Bell Bacterial Spot
- Pepper Bell Healthy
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

## Model
- Base model: MobileNetV2 (ImageNet weights), input size 224x224
- Head: Global Average Pooling, Dense(256), Dropout, Softmax (15 classes)
- Training: 5 epochs with the base frozen, then 5 epochs of fine-tuning (class weights used for imbalance)

## Model Performance
- Test images: 3,101 (held out, never used in training)
- Test accuracy: 94.58%
- Hardest classes: Tomato Early Blight and Tomato Target Spot

## Project Workflow
1. Load the PlantVillage dataset.
2. Split into train / validation / test sets.
3. Train MobileNetV2 with a custom classification head.
4. Fine-tune the top layers of the base model.
5. Evaluate on the test set.
6. Serve predictions through a FastAPI backend and React frontend.

## How to Run
1. Open `MLT_LEAF_DETECTION.ipynb` in Google Colab.
2. Download the dataset from Kaggle and upload it to your Google Drive.
3. Set the dataset path in the notebook.
4. Run the data split, training, fine-tuning and evaluation cells.
5. Start the FastAPI backend and the React frontend to upload a leaf image and see the prediction.

## Results
The fine-tuned model reached 94.58% accuracy on the held-out test set across 15 classes.

## Future Enhancements
- Add more crops and disease categories.
- Improve accuracy on difficult classes such as Tomato Early Blight and Target Spot.
- Test on real field photos (the dataset images are taken in controlled conditions).
- Deploy the web app online.

## Author
Kavana A
B.Tech CSE
