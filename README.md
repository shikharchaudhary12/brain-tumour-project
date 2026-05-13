# brain-tumour-project
Brain Tumour Detection Using VGG-16
This project provides an automated Computer-Aided Diagnosis (CAD) system that classifies brain MRI scans into four categories: Glioma, Meningioma, Pituitary Adenoma, and Normal.

Built using Python, TensorFlow, and Keras, it leverages the VGG-16 Convolutional Neural Network via transfer learning to achieve high classification accuracy (~95%).

To ensure clinical transparency and avoid "black-box" predictions, the model integrates Explainable AI (XAI) using Grad-CAM. This generates visual heatmaps precisely highlighting the specific tumor regions on the MRI.

The repository contains the data preprocessing pipeline (CLAHE), model training scripts, evaluation metrics, and the Grad-CAM visualization module.
