# Grounding DINO: Zero-Shot Open-Vocabulary Object Detection Analysis

![Python](https://img.shields.io/badge/Python-3.8-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![GroundingDINO](https://img.shields.io/badge/GroundingDINO-Open%20Vocabulary-green)
![ComputerVision](https://img.shields.io/badge/Computer%20Vision-Zero--Shot-orange)

A research-oriented evaluation of **Grounding DINO (GDino)** for zero-shot open-vocabulary object detection. This project investigates how different prompting strategies influence object localization, semantic understanding, and detection performance on a custom image dataset.

---

# Project Overview

Open-Vocabulary Object Detection (OVOD) enables models to detect objects using natural language prompts without task-specific training. While Grounding DINO demonstrates strong zero-shot capabilities, its performance depends heavily on prompt formulation.

This project evaluates the effect of prompt engineering on detection quality and analyzes the model's strengths, limitations, and semantic behavior in real-world scenarios.

---

# Research Objectives

* Evaluate Grounding DINO's zero-shot detection performance.
* Compare baseline and variable prompting strategies.
* Analyze semantic understanding and localization behavior.
* Identify limitations and failure modes of vision-language models.
* Provide practical recommendations for deploying OVOD systems.

---

# Tech Stack

* Python
* PyTorch
* Grounding DINO
* OpenCV
* Matplotlib
* NumPy
* COCO Evaluation Metrics

---

# Dataset

* Custom dataset consisting of 249 images.
* 60 images reserved for final evaluation.
* Images sourced from Kaggle datasets.
* COCO-style annotations used for quantitative evaluation.

---

# Prompting Strategies

## Baseline Prompts

Simple object labels:

```text
person
car
dog
bottle
chair
```

Characteristics:

* Direct object references.
* Strong performance on common objects.
* Lower semantic ambiguity.
* Consistent localization quality.

---

## Variable Prompts

Descriptive prompts containing contextual information:

```text
human standing near a vehicle
person walking on the road
plastic bottle placed on a table
```

Characteristics:

* Rich semantic information.
* Better contextual understanding.
* Increased risk of semantic expansion.
* Higher prompt sensitivity.

---

# Key Findings

## Semantic Expansion

Grounding DINO frequently detects semantically related objects that were not explicitly mentioned in the prompt.

Example:

Prompt:

```text
person near a vehicle
```

Model may additionally detect:

* car
* road
* traffic sign

---

## Ontology Sensitivity

The model sometimes interprets prompts using broader conceptual relationships, leading to false positives on related background structures.

---

## Granularity Challenges

Detection behavior changes significantly depending on prompt specificity.

Examples:

```text
bottle
```

vs

```text
cylindrical side of bottle
```

The model may focus on entirely different visual regions.

---

# Experimental Results

## Quantitative Evaluation

Evaluation Metric:

```text
Average Precision (AP @ IoU = 0.5)
```

Metrics were computed using COCO-style evaluation on the held-out test set.

### Performance Summary

| Prompt Strategy | Observation                                            |
| --------------- | ------------------------------------------------------ |
| Baseline        | Strong literal object detection                        |
| Variable        | Better semantic understanding but increased complexity |

---

## Qualitative Analysis

The project includes extensive visual inspection of:

* Bounding box accuracy
* Localization quality
* Prompt sensitivity
* False positive behavior
* Semantic expansion effects

### Sample Detection Results

> Add qualitative examples here.

```html
<p align="center">
<img src="Results/sample_detection_1.png" width="700">
</p>
```

---

# Methodology

## Environment

* Python 3.8
* PyTorch 1.13.1
* CUDA 11.7

## Model

* Grounding DINO
* Swin-T Backbone
* Inference Mode (`model.eval()`)

## Evaluation

* COCO-style AP metrics
* Visual qualitative analysis
* Prompt comparison experiments

---

# Practical Recommendations

Based on experimental findings:

### Prompt Design

Use descriptive and context-aware prompts instead of isolated object names.

### Granularity Control

Use multiple prompt variations when detecting object components and fine-grained structures.

### Validation

For production systems, combine confidence thresholds with human validation to reduce semantic overreach.

---

# Repository Structure

```bash
grounding-dino-zero-shot-detection/
│
├── Data/
│   └── Images
│
├── Annotations/
│   └── COCO_Format
│
├── Notebooks/
│   ├── Evaluation.ipynb
│   └── Visualization.ipynb
│
├── Results/
│   ├── Qualitative_Examples
│   └── results.json
│
├── README.md
└── requirements.txt
```

---

# Future Work

* Compare Grounding DINO with OWL-ViT and YOLO-World.
* Explore prompt optimization techniques.
* Investigate grounding performance on domain-specific datasets.
* Develop automated prompt refinement pipelines.

---

# Reference

Liu et al. (2023)

**Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection**

https://arxiv.org/abs/2303.05499

---

# Author

**Aakash Jaiswal**

AI/ML Engineer | Computer Vision Enthusiast

GitHub: Aakash0-04
