# Tomato Leaf Disease Detection 🍅🦠

**Tomato Leaf Disease Detection** is an AI-powered application that identifies diseases in tomato leaves using **YOLOv12**, a state-of-the-art object detection model. This project helps farmers and agricultural experts detect plant diseases early, improving crop health and yield.

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Technologies Used](#technologies-used)
- [Setup Instructions](#setup-instructions)
- [Usage](#usage)
- [Contributors](#contributors)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview
The project leverages **YOLOv12**, an advanced object detection model, to classify tomato leaf diseases. Users can upload images of tomato leaves and get accurate detection of diseases along with confidence scores. This system can help in timely interventions and better crop management.

---

## Features
- **Real-time Detection:** Detects tomato leaf diseases from images or live camera feed.  
- **Multi-class Classification:** Identifies multiple types of diseases, such as Early Blight, Late Blight, and Leaf Mold.  
- **Bounding Boxes:** Highlights affected areas on leaves with bounding boxes for clear visualization.  
- **Confidence Scores:** Provides confidence levels for each detected disease.  
- **Dataset Integration:** Trained on annotated tomato leaf images to ensure high accuracy.

---

## Dataset
- The model is trained on a **tomato leaf disease dataset** containing labeled images of healthy and diseased leaves.  
- Dataset sources include [Roboflow](https://roboflow.com/) and publicly available agricultural datasets.

---

## Technologies Used
- **Python:** Programming language for training and deployment.  
- **YOLOv12:** Object detection model used for leaf disease detection.  
- **PyTorch:** Deep learning framework for training the YOLOv12 model.  
- **OpenCV:** For image processing and real-time detection visualization.  
- **Streamlit / Flask:** Optional web interface for easy testing and deployment.

---

## Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/karthik1841/tomato-leaf-disease-prediction.git
cd tomato-leaf-disease-detection
Install dependencies

bash
Copy code
pip install -r requirements.txt
Download or prepare dataset

Place your training and validation images in the dataset/ directory.

Ensure the dataset is labeled correctly (YOLO format: .txt labels).

Train YOLOv12 model (Optional if pretrained weights are provided)

bash
Copy code
python train.py --data dataset.yaml --epochs 50 --img 640
Run the detection

bash
Copy code
python detect.py --weights best.pt --source test_images/
Usage
Upload a tomato leaf image to the system.

The model detects diseases and highlights affected areas with bounding boxes.

Review the detection results and confidence scores to identify disease type.

Use the detection to plan timely interventions for crop health.

Contributors
Karthik Palli – Lead Developer

License
This project is licensed under the MIT License. See the LICENSE file for details.

Acknowledgments
Thanks to the Roboflow community for providing annotated tomato leaf datasets.

Inspired by the need for early detection of plant diseases in agriculture.

⚠️ Disclaimer: This tool is designed for educational and research purposes and is not a replacement for professional agricultural advice.

yaml
Copy code
