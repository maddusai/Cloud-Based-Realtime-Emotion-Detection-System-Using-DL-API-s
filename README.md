# 📌 Cloud-Based Real-Time Emotion Detection System Using Deep Learning API'S

# 📖 Overview

The Cloud-Based Real-Time Emotion Detection System Using Deep Learning APIs is a web-based application that detects human emotions from facial expressions in real time.

The system captures images through a webcam, processes them using a Convolutional Neural Network (CNN) trained on the FER-2013 dataset, and predicts emotions such as happy, sad, angry, fear, surprise, disgust, and neutral. This project uses cloud computing to reduce local hardware requirements and improve scalability and performance.

# 🎯 Features

    🎥 Real-time emotion detection using webcam
    ☁️ Cloud-based processing
    🤖 Deep learning (CNN model)
    🌐 User-friendly web interface
    ⚡ Fast and scalable performance

# 🛠️ Technologies Used

🔹 Frontend
    HTML5
    CSS
🔹 Backend
    Python
    Flask
🔹 Libraries
    OpenCV
    NumPy
🔹 Dataset
    FER-2013

# 🚀 Platform Used
    Replit

# 🧠 System Architecture

The system follows a client-server architecture:
    1.Capture image via webcam
    2.Send image to backend server
    3.Preprocess image (resize, normalize, face detection)
    4.CNN model extracts features
    5.Emotion is predicted
    6.Result displayed on web interface

# ⚙️ Installation & Setup
    1️⃣ Github
    github: https://github.com/DurgaJayaMalleswariTommandru/emotion-detection
    cd emotion-detection
    2️⃣ Install Dependencies
    pip install flask opencv-python numpy tensorflow keras
    3️⃣ Run Application
    python app.py
    4️⃣ Open in Browser
    http://127.0.0.1:5000/

# 🔍 Working Process
    1.Capture image from webcam
    2.Convert image to grayscale
    3.Detect face using OpenCV
    4.Resize image to 48×48
    5.Normalize pixel values
    6.Pass image to CNN model
    7.Predict emotion
    8.Display result 

# 🔄 Deployment Flow
    1.Upload project files to Replit
    2.Install dependencies (flask, opencv, numpy)
    3.Run Flask app
    4.Replit provides a live web link
    5.Users can open and use the app from anywhere

## ▶️ Live Application
You can access the application using the link below:
🔗 https://replit.com/@charanteja0701/emotion-

# 📂 Project Structure
    emotion_detection/
    │
    ├── app.py                  # Flask backend
    ├── captured_image.jpg      # Saved captured image
    │
    ├── templates/
    │   └── index.html          # Frontend UI
    │
    ├── static/
    │   └── style.css           # Styling (optional)
    |
    |──README.md

# 👩‍💻 Authors
    G. Hema Nandini
    B. Harika
    T. Durga Jaya Malleswari
    B. Krishna Akshaya

# 📜 License

  This project is for academic purposes.