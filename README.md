# AI-Based Early Mastitis Detection in Dairy Cows Using YOLO

## 📌 Project Overview

Mastitis is one of the most common diseases affecting dairy cows. It causes inflammation of the udder and can lead to reduced milk production, poor milk quality, and economic losses for dairy farmers.

This project aims to develop an **AI-based early mastitis detection system using YOLO (You Only Look Once)**, a deep learning-based object detection model. The system analyses images of dairy cows to identify visual signs associated with mastitis and helps distinguish between healthy cows and cows showing possible mastitis symptoms.

The project uses Artificial Intelligence, Machine Learning, and Computer Vision techniques to support faster and more efficient disease screening.

## 🎯 Objectives

- To develop an AI-based system for early mastitis detection in dairy cows.
- To collect and prepare cow image datasets for model training.
- To annotate and verify images using Roboflow.
- To train a YOLO model for detecting mastitis-related visual patterns.
- To evaluate the trained model using performance metrics.
- To generate visual predictions from input images.
- To support early identification and improve dairy farm management.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **AI/ML:** Artificial Intelligence and Machine Learning
- **Deep Learning Model:** YOLO
- **Computer Vision:** Image Processing and Object Detection
- **Dataset Preparation:** Roboflow
- **Development Environment:** Google Colab
- **Visualization:** Prediction Bounding Boxes and Labels

## ⚙️ Project Workflow

1. **Dataset Collection:** Collect images of healthy cows and cows with mastitis-related visual signs.
2. **Image Annotation:** Annotate the collected images using Roboflow.
3. **Dataset Verification:** Verify image labels and annotations to maintain dataset quality.
4. **Image Preprocessing:** Prepare and organize images for model training.
5. **Model Training:** Train the YOLO model using the prepared dataset.
6. **Model Evaluation:** Evaluate the trained model using suitable performance metrics.
7. **Image-Based Prediction:** Provide a cow image as input to the trained model.
8. **Prediction Visualization:** Display the detected regions with labels and confidence scores.
9. **Result:** Identify the output as Healthy or Possible Mastitis based on the model's predictions.

## 🔄 System Architecture

Dataset Collection → Image Annotation → Dataset Verification → Image Preprocessing → YOLO Model Training → Model Evaluation → Image-Based Prediction → Prediction Visualization → Output

## ✨ Key Features

- AI-powered mastitis screening.
- YOLO-based object detection.
- Image-based disease identification.
- Automated prediction visualization.
- Healthy and Possible Mastitis classification.
- Software-based implementation without dedicated hardware requirements.

## 📊 Expected Outcome

The system aims to identify visual patterns associated with mastitis in dairy cows using a trained YOLO model. It provides prediction labels and visual detection results to assist in early screening.

The system is intended as a supportive screening tool and does not replace veterinary diagnosis.

## 📂 Project Structure

```text
AI-Mastitis-Detection/
│
├── dataset/
│   ├── images/
│   └── labels/
│
├── notebooks/
│   └── model_training.ipynb
│
├── runs/
│   └── detection/
│
├── results/
│
├── README.md
└── requirements.txt
```

*Note: The folder structure can be updated according to the actual files uploaded to the repository.*

## 🚀 Future Enhancements

- Improve model accuracy using larger and more diverse datasets.
- Develop a user-friendly web application.
- Enable real-time image and video analysis.
- Include additional mastitis-related visual categories.
- Improve prediction reliability through further model optimization.

## 👩‍💻 Project Domain

Artificial Intelligence | Machine Learning | Deep Learning | Computer Vision | Healthcare Technology | Agriculture Technology

## 📚 Dataset Reference

Sridharan, **Cow and Mastitis Detection Dataset**, Roboflow Universe.

Dataset Link: https://universe.roboflow.com/sridharan/cow-and-mastitis-detection-2wkm5

## ⚠️ Disclaimer

This project is developed for academic and research purposes. Its predictions are intended for preliminary screening and should not be considered a confirmed veterinary diagnosis.

---

**Project Title:** AI-Based Early Mastitis Detection in Dairy Cows Using YOLO

**Developed By:** Electronics and Communication Engineering Students
