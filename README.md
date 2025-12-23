🚗 License Plate Detection using YOLO

This project implements an object detection system to automatically detect vehicle license plates in images using the YOLO deep learning model. License plate detection is a key component of intelligent transportation systems and is widely used in traffic monitoring, parking management, and law enforcement applications.

📌 Objective

The main objective of this project is to develop a robust object detection model that can accurately locate vehicle license plates in images captured under different environmental and lighting conditions.

📊 Dataset Description

The dataset consists of images of vehicles where license plates are clearly visible. The images include variations such as:

Daytime and nighttime conditions

Different camera angles

Multiple backgrounds and environments

Only one class is used in this project:

0 → license_plate


All annotations are created in YOLO format using bounding boxes around license plates.

🧠 Methodology

The project follows these steps:

Collection of vehicle images containing visible license plates

Annotation of license plates using bounding boxes

Preparation of dataset in YOLO format

Training a pre-trained YOLO model on the custom dataset

Fine-tuning the model to improve detection accuracy

Testing the trained model on unseen images

🛠️ Tools & Technologies

Python

YOLO (Ultralytics)

Jupyter Notebook / Google Colab

OpenCV

NumPy

⚙️ Model Training

A pre-trained YOLO model was used and fine-tuned on the custom license plate dataset. Training parameters such as epochs, batch size, and image resolution were adjusted to achieve better detection performance while avoiding overfitting.

📈 Results

The trained model successfully detects vehicle license plates in various real-world scenarios. The results demonstrate accurate localization of license plates using bounding boxes, even under challenging lighting and background conditions.