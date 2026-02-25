🚀 OutSlayer – Off-Road Semantic Segmentation

Duality AI Hackathon Submission

📌 Overview

OutSlayer is a deep learning–based semantic segmentation system developed for the Duality AI Hackathon.

The objective of this project is to accurately segment off-road scenes into predefined terrain and object classes using a transformer-based vision model.

The solution leverages SegFormer (MiT-B0 backbone) for robust multi-class pixel-wise classification under diverse off-road conditions.

🎯 Problem Statement

Perform semantic segmentation on off-road images by assigning each pixel to one of the predefined classes provided in the dataset.

Challenges:

Complex terrain variation

Class imbalance

Small object regions

Visual similarity between terrain categories

Real-world noise and illumination changes

🏗 Model Architecture

We used:

Model: SegFormer (MiT-B0 backbone)

Pretrained on: ADE20K

Fine-tuned on: Duality Offroad Dataset

Framework: PyTorch + HuggingFace Transformers

Loss Function: Cross Entropy Loss

Optimizer: AdamW

Scheduler: Cosine Annealing

Mixed Precision: Enabled (AMP)

📊 Dataset Details
Split	Images
Train	2857
Val	317
Test	2004

Each mask contains 7 classes.

Raw mask values:

[200, 300, 500, 550, 800, 7100, 10000]

These were mapped to:

[0, 1, 2, 3, 4, 5, 6]
🔄 Training Configuration

Input Resolution: 384 × 384

Batch Size: 6

Epochs: 30

Learning Rate: 2e-4

Weight Decay: 1e-4

Data Augmentations:

Random Horizontal Flip

Random Rotation

Resize & Normalization

Best model checkpoint saved as:

runs/best_baseline.pth
📈 Final Validation Performance

After 30 epochs of training:

Best Validation mIoU: 0.5794

Final evaluation results:

Final Val Loss:      0.6299
Final Val IoU:       0.6247
Final Val Dice:      0.7576
Final Val Accuracy:  0.8727
🧪 Evaluation Metrics

We computed:

Mean Intersection over Union (mIoU)

Dice Score

Pixel Accuracy

Validation Loss

IoU was calculated per class and averaged across valid classes.

📦 Submission Details

Generated segmentation masks for:

1002 Test Images

Submission file:

submission.zip

Structure inside zip:

submission_masks/
    0000001.png
    0000002.png
    ...

All masks are:

Correct resolution

Class-mapped (0–6)

PNG format

▶️ How to Reproduce

Open OutSlayer.ipynb

Install required libraries

Download dataset

Run training cells (30 epochs)

Best model saved automatically

Run inference block to generate submission masks

Zip submission_masks folder

🗂 Project Structure
OutSlayer/
│
├── README.md
├── OutSlayer.ipynb
├── best_baseline.pth
├── submission.zip
│
├── Report/
│   └── OutSlayer_Duality_AI_Hackathon_Report.pdf
│
├── PPT/
│   └── OutSlayer_Presentation.pdf
│
└── .gitignore
🚀 Key Highlights

Transformer-based segmentation

Proper class remapping

Spatial upsampling fix applied

Mixed precision training

Robust validation pipeline

Clean reproducible workflow

👥 Team

Team Name: OutSlayer

Duality AI Hackathon Submission – 2026
