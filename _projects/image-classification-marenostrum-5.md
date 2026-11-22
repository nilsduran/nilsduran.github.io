---
layout: project
priority: 3
title: Deep Learning on MareNostrum 5
subtitle: Training Image Classifiers on BSC Supercomputing Infrastructure
type: project
image_format: png
index_description: "Custom CNNs trained in TensorFlow/Keras on the MAMe art-medium dataset (29 classes) on the MareNostrum 5 supercomputer at BSC."
executive_summary: "Coursework project in Advanced Neural Networks and Deep Learning (XNDL, UPC), done in a pair. We trained and iterated on custom convolutional networks for the high-resolution MAMe museum-art dataset (29 art-medium classes) on MareNostrum 5, submitting multi-GPU jobs through Slurm over six experiment cycles and reaching about 70% test accuracy."
technologies:
  - TensorFlow / Keras
  - Slurm Workload Manager
  - MareNostrum 5 (BSC)
  - Convolutional Neural Networks
  - scikit-learn (metrics)
  - Python
  - Bash Scripting
key_achievements:
  - "Ran multi-GPU training jobs on MareNostrum 5 through Slurm (sbatch launcher scripts)"
  - "Iterated through six experiment cycles: architecture, optimizer (SGD, Adam, Adamax) and early-stopping patience"
  - "Reached about 70% test accuracy on a balanced 29-class test set of 1,450 images"
  - "Evaluated each cycle with classification reports and confusion matrices"
accuracy: "~70% accuracy"
dataset_size: "29 classes"
improvement: "HPC Experiments"
architecture_description: "Custom CNNs built with Keras (convolutional blocks, global average pooling and dense layers with softmax over 29 classes), trained on 256x256 inputs with horizontal-flip augmentation. Jobs were submitted to the MareNostrum 5 GPU partition with Slurm batch scripts."
challenges:
  - problem: Experiment Management on a Shared Cluster
    description: Each training run is a queued batch job, so every experiment has to be planned, logged and reproducible.
    solution: Organized the work in numbered experiment cycles with saved logs, training curves and confusion matrices to compare architectures, optimizers and early-stopping settings.
learnings: "Working with Slurm and a real HPC cluster taught me how to plan experiments around job queues and to compare training runs systematically."
---

## Project Overview

As part of the Advanced Neural Networks and Deep Learning (XNDL) course at UPC, my teammate and I trained image classifiers on **MareNostrum 5**, the supercomputer of the **Barcelona Supercomputing Center (BSC)**, which provided the compute for the course.

The **MAMe (Museum Art Mediums)** dataset contains high-resolution museum images labelled with 29 art-medium classes (materials and techniques), which makes it a fine-grained classification problem.

---

## Technical Highlights

### 1. Cluster Workflow
- **Slurm jobs:** submitted multi-GPU training runs with `sbatch` launcher scripts that load the cluster's TensorFlow module.
- **Experiment cycles:** six numbered cycles, each with its own logs, curves and metrics.

### 2. Model & Training
- **Architecture:** custom Keras CNNs with global average pooling and a 29-way softmax head.
- **Training setup:** 256x256 inputs, horizontal-flip augmentation, and comparisons between SGD, Adam and Adamax and between early-stopping patience values.

---

## Results

- **Test accuracy:** about 70% (0.69 to 0.70 across the final cycles) on a 1,450-image test set.
- **Evaluation:** per-class precision, recall and F1 with confusion matrices for every cycle.
