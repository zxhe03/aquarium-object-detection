<h1 align="center">Looking for Nemo</h1>

<p align="center">
<strong>Aquarium Object Detection with YOLOv8 and Faster R-CNN</strong><br>
Advanced Deep Learning for Image Processing | Uppsala University | 2025
</p>

<p align="center">
<img src="https://img.shields.io/badge/Language-Python-blue"/>
<img src="https://img.shields.io/badge/Framework-PyTorch-red"/>
<img src="https://img.shields.io/badge/Model-YOLOv8-green"/>
<img src="https://img.shields.io/badge/Framework-Detectron2-orange"/>
</p>

## Overview

Looking for Nemo is a computer vision course project exploring deep learning-based object detection for aquatic animals.

The project compares YOLOv8 and Faster R-CNN, investigating transfer learning, data augmentation, class imbalance, and model performance optimization on a relatively small image dataset.

<p align="center">
  <img src="detection-results.png" width="800" alt="Aquarium Object Detection Results"/>
</p>

<p align="center">
  <em>Qualitative examples of object detection on aquarium images.</em>
</p>

## Project Objectives

- Train and evaluate single-stage and two-stage object detection models.
- Investigate the effectiveness of transfer learning.
- Explore strategies for addressing class imbalance.
- Compare different training and optimization strategies.
- Analyze model performance and detection limitations.

## Dataset

The Aquarium Dataset contains approximately 638 annotated images covering seven object classes:

- Fish
- Jellyfish
- Penguin
- Puffin
- Shark
- Starfish
- Stingray

Two annotation formats were used:

- YOLO format for YOLOv8
- COCO format for Faster R-CNN

## Model Architectures

| Model | Description |
|---|---|
| YOLOv8 | Single-stage object detection |
| Faster R-CNN | Two-stage object detection using ResNet-50 with Feature Pyramid Network (FPN) |

## Training Strategies

Several training strategies were explored:

- COCO-pretrained model weights
- Transfer learning
- Class oversampling
- Color jitter
- Geometric transformations
- Mosaic augmentation for YOLOv8
- Focal loss for Faster R-CNN

## Experimental Results

### YOLOv8

<p align="center">
  <img src="yolo-performance.png" width="800" alt="YOLOv8 Performance Comparison"/>
</p>

<p align="center">
  <em>YOLOv8 performance comparison across different training strategies.</em>
</p>

| Training Strategy | mAP@50 |
|---|---:|
| Baseline Nano | 0.35 |
| Baseline X | 0.49 |
| Oversampled Nano | 0.51 |
| Pretrained + Mosaic Augmentation | 0.74 |
| Oversampled + Pretrained Nano | 0.74 |
| Pretrained + Geometry | 0.75 |
| Pretrained Nano | 0.75 |
| Pretrained + Flip | 0.77 |
| Pretrained + Color Jitter | 0.77 |
| Best Reported Configuration | **0.80** |

### Faster R-CNN

Faster R-CNN was implemented using Detectron2 with the pretrained faster_rcnn_R_50_FPN_3x model.

<p align="center">
  <img src="faster-rcnn-performance.png" width="800" alt="Faster R-CNN Performance Comparison"/>
</p>

<p align="center">
  <em>Comparison of Faster R-CNN training strategies on the validation set.</em>
</p>

| Training Strategy | Validation mAP@50 |
|---|---:|
| Baseline | 64.97% |
| Data Augmentation | 60.39% |
| Oversampling | **67.51%** |
| Focal Loss | 61.04% |

## Key Findings

- Transfer learning substantially improved YOLOv8 performance compared with training from scratch.
- Oversampling helped address class imbalance.
- The best reported YOLOv8 configuration achieved a mAP@50 of 0.80.
- Oversampling achieved the highest validation mAP@50 among the tested Faster R-CNN configurations.
- Small-object detection and class imbalance remained important challenges.

The results reflect the experimental configurations used in this course project. A strict comparison between the two models requires identical evaluation conditions.

## Limitations and Future Work

- Relatively small annotated dataset
- Imbalanced object classes
- Limited small-object detection performance
- Model generalization to unseen images
- Further optimization of augmentation and sampling strategies

## Technologies

<p align="left">
<img src="https://skillicons.dev/icons?i=python,pytorch" />
</p>

YOLOv8 · Faster R-CNN · Detectron2 · Computer Vision · Transfer Learning · Object Detection

## Project Information

- University: Uppsala University
- Course: Advanced Deep Learning for Image Processing
- Year: 2025
- Team Members: Liv Olofsson, Zixuan He, Lan Xiao

## Code Availability

This repository serves as a project showcase documenting the methodology, experimental results, and key findings of a collaborative university course project.

The original training and evaluation scripts are currently unavailable.
