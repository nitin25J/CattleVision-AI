# 🐄 CattleVision AI
### AI-Powered Indian Cattle Breed Identification System

CattleVision AI is a **computer-vision-based web application** that identifies Indian cattle breeds from images using deep learning.

The system uses a **fine-tuned EfficientNet-B0 model**, implemented with **PyTorch**, to classify cattle images into **18 selected Indian cattle breeds**, achieving **90% test accuracy** on the evaluated dataset.

It provides an end-to-end AI-powered workflow, allowing users to upload cattle images through a web interface and receive breed predictions through a backend inference API.

---

### 🚀 Live Demo

| Component | Link |
|---|---|
| **Frontend Application** | [CattleVision AI](https://cattle-vision-ai-iota.vercel.app/) |
| **Backend API** | [CattleVision Backend](https://cattlevision-backend.onrender.com) |

---

### ✨ Key Features

- 🐄 **18 Indian Cattle Breeds:** Identifies 18 selected Indian cattle breeds.
- 🧠 **Deep Learning Model:** Uses fine-tuned EfficientNet-B0.
- 🎯 **90% Test Accuracy:** Performance achieved on the evaluated test dataset.
- ⚡ **AI-Powered Inference:** Processes uploaded images through a backend API.
- 🖼️ **Image-Based Classification:** Upload cattle images to obtain breed predictions.
- 🌐 **Full-Stack Web Application:** Integrated frontend and backend deployment.

---

### 🎯 Problem Statement

Identifying cattle breeds manually can be challenging, particularly when different breeds share similar physical characteristics.

Traditional identification often depends on visual expertise and domain knowledge, which may not always be readily available to farmers, field workers, researchers, and other users.

CattleVision AI addresses this challenge by providing an accessible, AI-assisted image-based approach to identifying supported Indian cattle breeds.

---

### 💡 Proposed Solution

CattleVision AI allows users to upload cattle images through an interactive web interface.

The uploaded image is transmitted to the backend API, where it undergoes image preprocessing before being passed to the trained EfficientNet-B0 model.

The model performs image classification and generates a breed prediction, which is returned to the frontend and presented to the user.

---

### 🛠️ Core Technologies

| Technology | Purpose |
|---|---|
| EfficientNet-B0 | Deep learning image classification |
| PyTorch | Model development and inference |
| Computer Vision | Image-based cattle identification |
| Frontend Web Application | User interaction and image upload |
| Backend API | Image processing and model inference |
| Vercel | Frontend deployment |
| Render | Backend deployment |

---

### 📊 Model Performance

| Metric | Result |
|---|---|
| Model Architecture | EfficientNet-B0 |
| Deep Learning Framework | PyTorch |
| Supported Classes | 18 Indian Cattle Breeds |
| Test Accuracy | 90% |
