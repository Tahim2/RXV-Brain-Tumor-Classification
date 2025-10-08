RXV: Brain Tumor Classification using CNN Ensembles

This repository contains the implementation of RXV, a hybrid deep learning model for classifying brain tumors from MRI scans. The model integrates ResNet50V2, VGG16, and Xception architectures, combined using a Random Forest meta-learner for final prediction.

🧠 Overview

Dataset: Brain MRI images (Glioma, Meningioma, Pituitary, Normal)

Preprocessing: CLAHE contrast enhancement, extensive augmentation

Model: CNN ensemble with Random Forest stacking

Performance: Achieved 99.56% accuracy on the test set

Interpretability: Grad-CAM visualizations for tumor localization

⚙️ Requirements:

Python >= 3.8  
TensorFlow >= 2.9  
scikit-learn  
OpenCV  
matplotlib  

🚀 How to Run

Clone the repository

Install dependencies

Run rxv_train.py to train the ensemble

View Grad-CAM results using gradcam_visualize.py

🧩 Results

RXV achieved state-of-the-art performance and strong interpretability, demonstrating its potential for reliable clinical decision support.
