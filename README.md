# CattleVision AI
### AI-Powered Indian Cattle Breed Identification System

CattleVision AI is a **computer-vision-based web application** that identifies Indian cattle breeds from images using deep learning.

The system uses a **fine-tuned EfficientNet-B0 model**, implemented with **PyTorch**, to classify cattle images into **18 selected Indian cattle breeds**, achieving **90% test accuracy** on the evaluated dataset.

It provides an end-to-end AI-powered workflow, allowing users to upload cattle images through a web interface and receive breed predictions through a backend inference API.

---

## Live Demo

| Component | Deployment |
|---|---|
| Frontend Application | [CattleVision AI](https://cattle-vision-ai-iota.vercel.app/) |
| Backend API | [CattleVision Backend](https://cattlevision-backend.onrender.com) |

---

## Key Features

- **18 Indian Cattle Breeds:** Identifies 18 selected Indian cattle breeds.
- **Deep Learning Model:** Uses fine-tuned EfficientNet-B0.
- **90% Test Accuracy:** Performance achieved on the evaluated test dataset.
- **AI-Powered Inference:** Processes uploaded images through a backend API.
- **Image-Based Classification:** Upload cattle images to obtain breed predictions.
- **Full-Stack Deployment:** Integrated frontend and backend deployment.

---

## Problem Statement

Identifying cattle breeds manually can be challenging, particularly when different breeds share similar physical characteristics.

Traditional identification often depends on visual expertise and domain knowledge, which may not always be readily available to farmers, field workers, researchers, and other users.

CattleVision AI addresses this challenge by providing an accessible, AI-assisted image-based approach to identifying supported Indian cattle breeds.

---

## Proposed Solution

CattleVision AI allows users to upload cattle images through an interactive web interface.

The uploaded image is transmitted to the backend API, where it undergoes image preprocessing before being passed to the trained EfficientNet-B0 model.

The model performs image classification and generates a breed prediction, which is returned to the frontend and presented to the user.

---

## Core Technologies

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

## Model Performance

| Metric | Result |
|---|---|
| Model Architecture | EfficientNet-B0 |
| Deep Learning Framework | PyTorch |
| Supported Classes | 18 Indian Cattle Breeds |
| Test Accuracy | 90% |

---
---

## System Architecture

CattleVision AI follows a modular client-server architecture that integrates a web-based frontend with a backend inference API and a fine-tuned deep learning model.

The system processes cattle images through a sequential pipeline, beginning with image upload and ending with breed prediction.

### High-Level Architecture

```mermaid
flowchart TD
    A["USER<br/>Cattle Image Upload"]

    subgraph FRONTEND["PRESENTATION LAYER"]
        B["Web Application"]
        C["Image Upload Interface"]
        D["Request Handler"]
    end

    subgraph BACKEND["BACKEND PROCESSING LAYER"]
        E["Backend API<br/>Render"]
        F["Image Reception"]
        G["Image Preprocessing"]
    end

    subgraph AI["AI INFERENCE LAYER"]
        H["EfficientNet-B0"]
        I["PyTorch Inference"]
        J["18-Class Classification"]
        K["Breed Prediction"]
    end

    subgraph OUTPUT["RESPONSE LAYER"]
        L["Prediction Response"]
        M["Result Display"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M

    classDef blue fill:#082F55,stroke:#3B82F6,color:#FFFFFF,stroke-width:1.5px;

    class A,B,C,D,E,F,G,H,I,J,K,L,M blue;

    style FRONTEND fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style BACKEND fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style AI fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style OUTPUT fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF

    linkStyle default stroke:#3B82F6,stroke-width:1.8px
```

### Architecture Components

| Layer | Component | Responsibility |
|---|---|---|
| Presentation | Web Application | Provides the user interface |
| Presentation | Image Upload | Accepts cattle images |
| Backend | Backend API | Receives image requests |
| Backend | Image Preprocessing | Prepares images for model inference |
| AI Inference | EfficientNet-B0 | Extracts image features |
| AI Inference | PyTorch | Executes model inference |
| Classification | 18-Class Classifier | Determines the predicted breed |
| Response | Prediction Handler | Returns the prediction to the frontend |

### Application Workflow

1. **Image Upload:** The user selects and uploads a cattle image through the web application.
2. **API Communication:** The frontend sends the image to the backend API.
3. **Image Processing:** The backend receives and preprocesses the uploaded image.
4. **Model Inference:** The processed image is passed to the fine-tuned EfficientNet-B0 model.
5. **Breed Classification:** The model predicts the most likely breed among the 18 supported classes.
6. **Response Generation:** The backend returns the prediction to the frontend.
7. **Result Display:** The predicted cattle breed is presented to the user.

### Deployment Architecture

| Component | Platform | Deployment URL |
|---|---|---|
| Frontend | Vercel | [cattle-vision-ai-iota.vercel.app](https://cattle-vision-ai-iota.vercel.app/) |
| Backend API | Render | [cattlevision-backend.onrender.com](https://cattlevision-backend.onrender.com) |

---
