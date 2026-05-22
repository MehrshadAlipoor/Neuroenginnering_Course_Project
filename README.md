# Neural Decoding of Visual Stimuli from fMRI Data

This repository contains the code, architecture search pipeline, and explainability analysis for **Sub Project 02: Architecture Search**, developed as part of the *Neuroengineering* course at Politecnico di Milano (Fall 2025).

## 📌 Project Overview
The objective of this project is to decode perceived visual stimuli from human brain activity using deep learning. Given an fMRI activation map mapped to specific Regions of Interest (ROIs), the core task is to classify the brain activity into its corresponding semantic superclass (e.g., classifying a perceived image of a bird into the 'Bird' category).

The project workflow is structured into three main phases:
1. **Architecture Research:** Comparing standard deep learning baselines with biologically inspired complex architectures.
2. **Handling Class Imbalance:** Engineering strategies to manage highly skewed sample distributions across stimulus categories.
3. **Model Explainability:** Using attribution methods to map deep learning decisions back to voxel-level brain activity.

---

## 🛠️ Methods and Materials

### 1. Deep Learning Architectures
We explored and evaluated several model families to identify the optimal configuration for neural decoding:
* **Baseline Models:** Simple Multi-Layer Perceptron (MLP), MLP integrated with specific ROI branches, Bidirectional LSTM (BiLSTM) + ROI, and Transformer-based models.
* **Biologically Inspired / Complex Models:** 3D Convolutional Neural Networks (3D-CNN) to exploit spatial voxel dependencies, and Bidirectional Gated Recurrent Units (BiGRU).

### 2. Class Imbalance Mitigation
The dataset exhibits significant class imbalance, with a high concentration of samples in generic categories like *Implements, containers, misc. objects* compared to minority classes like *Dogs* or *Recreational, Musical*. To address this, we integrated:
* **Cost-Sensitive Learning:** Dynamic class weights during loss calculation.
* **Dimensionality Reduction:** Feature extraction via Principal Component Analysis (PCA) and Autoencoders to condense the 4,466-dimensional input voxel space.
* **Data Augmentation:** Leveraging features from pre-trained computer vision models (**ResNet 50** and **MobileNetV3Small**) to enrich the training representation.

### 3. Explainability (XAI)
To validate the model's neuroscientific plausibility, we implemented **Integrated Gradients (IG)**. 
* Attribution scores are computed at the model output level.
* Scores are mapped back into the original 3D voxel space using the inverse transformations of PCA and StandardScaler.
* This allows visualization of the top 20 positive and negative contributing voxels to ensure the model focuses on high-level visual cortex processing rather than training artifacts.

---

## 📊 Results

### Baseline & Dimensionality Reduction Models
| Architecture | Accuracy | F1 Score (Macro) |
| :--- | :---: | :---: |
| **PCA + MLP** *(Best Baseline)* | **0.54** | **0.58** |
| Simple MLP | 0.51 | 0.53 |
| MLP + ROI | 0.50 | 0.54 |
| Transformer + ROI | 0.40 | 0.43 |
| Auto Encoder + MLP | 0.39 | 0.43 |
| BiLSTM + ROI | 0.30 | 0.34 |

### Biologically Inspired Models
| Architecture | Accuracy | F1 Score (Macro) |
| :--- | :---: | :---: |
| **BiGRU** *(Overall Best Model)* | **0
