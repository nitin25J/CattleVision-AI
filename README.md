# CattleVision AI
### AI-Powered Indian Cattle Breed Identification System.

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
---

## AI Model Architecture

CattleVision AI uses **EfficientNet-B0**, a convolutional neural network (CNN) architecture, for image-based cattle breed classification.

The model is fine-tuned using a cattle image dataset to recognize visual characteristics and distinguish between 18 selected Indian cattle breeds.

PyTorch is used to implement the model and execute inference on uploaded cattle images.

### Model Specifications

| Component | Description |
|---|---|
| Model Architecture | EfficientNet-B0 |
| Model Type | Convolutional Neural Network (CNN) |
| Deep Learning Framework | PyTorch |
| Learning Approach | Fine-Tuning |
| Classification Task | Multi-Class Image Classification |
| Output Classes | 18 Indian Cattle Breeds |
| Test Accuracy | 90% |

### Model Architecture Diagram

The following diagram illustrates the conceptual flow of image data through the EfficientNet-B0 classification pipeline.

```mermaid
flowchart TD

    A["Input Cattle Image"]

    subgraph PREPROCESSING["IMAGE PREPROCESSING"]
        B["Image Loading"]
        C["Image Resizing"]
        D["Normalization & Transformation"]
    end

    subgraph MODEL["EFFICIENTNET-B0 MODEL"]
        E["Input Tensor"]
        F["Convolutional Stem"]
        G["MBConv Blocks"]
        H["Feature Extraction"]
        I["Global Average Pooling"]
        J["Classification Layer"]
    end

    subgraph PREDICTION["CLASSIFICATION OUTPUT"]
        K["18 Breed Class Scores"]
        L["Predicted Breed"]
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

    classDef blue fill:#082F55,stroke:#3B82F6,color:#FFFFFF,stroke-width:1.5px;

    class A,B,C,D,E,F,G,H,I,J,K,L blue;

    style PREPROCESSING fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style MODEL fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style PREDICTION fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF

    linkStyle default stroke:#3B82F6,stroke-width:1.8px
```

### Deep Learning Workflow

**1. Image Input**

The system receives a cattle image uploaded by the user.

**2. Image Preprocessing**

The input image is prepared for model inference through image transformations and preprocessing.

**3. Feature Extraction**

EfficientNet-B0 processes the image through its convolutional layers and MBConv blocks to extract meaningful visual features.

**4. Feature Aggregation**

Global Average Pooling aggregates the extracted feature representations.

**5. Classification**

The classification layer generates scores corresponding to the 18 supported cattle breed categories.

**6. Breed Prediction**

The model selects the most likely breed based on the classification output.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 90% |
| Number of Classes | 18 |
| Architecture | EfficientNet-B0 |
| Framework | PyTorch |

---


---

---

## Image Processing & Prediction Workflow

CattleVision AI follows an image-to-prediction workflow in which uploaded cattle images are transmitted to the backend API, processed and evaluated by the trained EfficientNet-B0 model.

The backend handles the inference request and returns the classification result to the frontend.

### Image Processing Pipeline

```mermaid
flowchart TD
    A["User Selects Cattle Image"]

    subgraph UPLOAD["IMAGE UPLOAD"]
        B["Frontend Upload Interface"]
        C["Image Submission"]
    end

    subgraph API["BACKEND API"]
        D["Receive Image Request"]
        E["Extract Uploaded Image"]
        F["Validate and Prepare Image"]
    end

    subgraph PROCESSING["IMAGE PROCESSING"]
        G["Image Preprocessing"]
        H["Tensor Conversion"]
    end

    subgraph INFERENCE["MODEL INFERENCE"]
        I["Fine-Tuned EfficientNet-B0"]
        J["Execute PyTorch Inference"]
        K["Generate Class Predictions"]
        L["Select Predicted Breed"]
    end

    subgraph RESULT["PREDICTION RESPONSE"]
        M["Backend Response"]
        N["Frontend Result Display"]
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
    M --> N

    classDef blue fill:#082F55,stroke:#3B82F6,color:#FFFFFF,stroke-width:1.5px

    class A,B,C,D,E,F,G,H,I,J,K,L,M,N blue

    style UPLOAD fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style API fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style PROCESSING fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style INFERENCE fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style RESULT fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF

    linkStyle default stroke:#3B82F6,stroke-width:1.8px
```

### Step-by-Step Processing

| Stage | Operation | Description |
|---|---|---|
| 01 | Image Selection | User selects a cattle image. |
| 02 | Image Upload | Frontend submits the image to the backend API. |
| 03 | Image Reception | Backend receives the uploaded image. |
| 04 | Image Preparation | Image is prepared for model processing. |
| 05 | Preprocessing | Image transformations are applied. |
| 06 | Tensor Conversion | Image data is converted into a model-compatible representation. |
| 07 | Model Inference | EfficientNet-B0 processes the input using PyTorch. |
| 08 | Classification | Model generates scores for supported breed classes. |
| 09 | Prediction | The most likely breed is selected. |
| 10 | Response | Prediction is returned to the frontend. |

### Request-Response Sequence Diagram

```mermaid
sequenceDiagram
    autonumber

    actor User
    participant UI as Frontend
    participant API as Backend API
    participant PP as Image Processor
    participant AI as EfficientNet-B0

    User->>UI: Select cattle image
    UI->>UI: Prepare upload request
    UI->>API: Submit image
    API->>API: Receive image
    API->>PP: Process uploaded image
    PP-->>API: Return processed image
    API->>AI: Send image for inference
    AI->>AI: Execute PyTorch inference
    AI-->>API: Return classification output
    API->>API: Prepare prediction response
    API-->>UI: Return predicted breed
    UI-->>User: Display breed prediction
```

### Prediction Output

The model produces a classification result corresponding to one of the 18 supported cattle breeds.

The backend returns the prediction to the frontend, where it is presented to the user.

---

### Supported Breed Classification

The classification model supports 18 selected Indian cattle breed categories.

| Attribute | Value |
|---|---|
| Total Supported Breeds | 18 |
| Classification Approach | Multi-Class Classification |
| Prediction Architecture | Fine-Tuned EfficientNet-B0 |
| Inference Framework | PyTorch |

*The individual breed names will be documented here once the actual model class mapping is available. This avoids introducing incorrect breed labels into the project documentation.*

### Dataset and Model Relationship


---

## Model Training, Fine-Tuning & Evaluation

CattleVision AI uses a fine-tuned **EfficientNet-B0** deep learning model implemented with PyTorch.

The model is adapted for Indian cattle breed identification through a supervised image classification task involving 18 selected breed categories.

The training process enables the model to learn distinguishing visual features from cattle images and use these learned representations to classify previously unseen images.

### Training Architecture

```mermaid
flowchart TD

    A["Labeled Cattle Image Dataset"]

    subgraph PREPARATION["DATA PREPARATION"]
        B["Image Loading"]
        C["Image Preprocessing"]
        D["Breed Label Association"]
    end

    subgraph MODEL["MODEL CONFIGURATION"]
        E["EfficientNet-B0"]
        F["Fine-Tuning"]
        G["18-Class Classification"]
    end

    subgraph TRAINING["MODEL TRAINING"]
        H["Training Images"]
        I["Forward Propagation"]
        J["Classification Output"]
        K["Loss Calculation"]
        L["Backpropagation"]
        M["Weight Optimization"]
    end

    subgraph EVALUATION["MODEL EVALUATION"]
        N["Trained Model"]
        O["Test Image Dataset"]
        P["Prediction & Evaluation"]
        Q["90% Test Accuracy"]
    end

    A --> B
    A --> D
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
    M --> I
    M --> N
    N --> O
    O --> P
    P --> Q

    classDef blue fill:#082F55,stroke:#3B82F6,color:#FFFFFF,stroke-width:1.5px;

    class A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q blue;

    style PREPARATION fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style MODEL fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style TRAINING fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style EVALUATION fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF

    linkStyle default stroke:#3B82F6,stroke-width:1.8px
```

### Model Development Process

| Stage | Description |
|---|---|
| Dataset Preparation | Organizing cattle images with their corresponding breed labels. |
| Image Preprocessing | Preparing image inputs for EfficientNet-B0. |
| Model Configuration | Configuring EfficientNet-B0 for the 18-class classification task. |
| Fine-Tuning | Adapting the model for Indian cattle breed identification. |
| Forward Propagation | Generating classification outputs from input images. |
| Loss Calculation | Measuring the difference between predictions and actual labels. |
| Backpropagation | Computing gradients to update model parameters. |
| Model Optimization | Updating model weights during training. |
| Evaluation | Assessing classification performance on the test dataset. |

### Model Evaluation

The trained model is evaluated on the test dataset to measure its ability to identify supported cattle breeds.

<details>
<summary>Model Performance Summary</summary>

| Evaluation Parameter | Result |
|---|---|
|


The dataset provides the visual examples used to develop the classification model....

The trained model learns image representations associated with the supported breed categories and uses these learned representations to generate predictions for previously unseen input images.

---

## Backend Architecture & API Communication

CattleVision AI uses a backend API deployed on Render to handle image upload requests, process incoming cattle images and execute deep learning model inference.

The backend acts as the communication layer between the frontend application and the trained EfficientNet-B0 classification model.

### Backend Architecture Diagram

```mermaid
flowchart TD
    A["Frontend Application"]

    subgraph COMMUNICATION["API COMMUNICATION"]
        B["HTTP Request"]
        C["Image Upload Payload"]
    end

    subgraph BACKEND["BACKEND API - RENDER"]
        D["API Endpoint"]
        E["Request Handling"]
        F["Image Extraction"]
        G["Image Preprocessing"]
    end

    subgraph INFERENCE["AI INFERENCE ENGINE"]
        H["PyTorch Runtime"]
        I["EfficientNet-B0 Model"]
        J["18-Class Prediction"]
    end

    subgraph RESPONSE["RESPONSE HANDLING"]
        K["Prediction Result"]
        L["API Response"]
        M["Frontend Result Interface"]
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

    classDef blue fill:#082F55,stroke:#3B82F6,color:#FFFFFF,stroke-width:1.5px

    class A,B,C,D,E,F,G,H,I,J,K,L,M blue

    style COMMUNICATION fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style BACKEND fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style INFERENCE fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style RESPONSE fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF

    linkStyle default stroke:#3B82F6,stroke-width:1.8px
```

### Backend Responsibilities

| Component | Responsibility |
|---|---|
| API Endpoint | Receives requests from the frontend. |
| Request Handler | Manages incoming image prediction requests. |
| Image Extraction | Retrieves the uploaded cattle image. |
| Image Preprocessing | Prepares image data for model inference. |
| PyTorch Runtime | Executes the deep learning inference process. |
| EfficientNet-B0 | Performs cattle breed classification. |
| Response Handler | Returns the prediction result to the frontend. |

### Frontend-Backend Communication

The frontend and backend communicate through HTTP-based API requests.

The following sequence diagram illustrates the request-response interaction.

```mermaid
sequenceDiagram
    autonumber

    actor User
    participant FE as Frontend - Vercel
    participant BE as Backend API - Render
    participant ML as PyTorch Model

    User->>FE: Upload cattle image
    FE->>BE: Send image prediction request
    BE->>BE: Receive and process image
    BE->>ML: Pass preprocessed image
    ML->>ML: Execute EfficientNet-B0 inference
    ML-->>BE: Return breed prediction
    BE-->>FE: Send prediction response
    FE-->>User: Display classification result
```

### Deployment Configuration

| Component | Hosting Platform | URL |
|---|---|---|
| Frontend Application | Vercel | [Open Frontend](https://cattle-vision-ai-iota.vercel.app/) |
| Backend API | Render | [Open Backend](https://cattlevision-backend.onrender.com) |

---


---

## Application Interface & User Interaction

CattleVision AI provides a web-based interface that allows users to interact with the cattle breed classification system without directly interacting with the underlying deep learning model.

The frontend serves as the presentation layer, enabling image submission, communication with the backend API and visualization of prediction results.

### Frontend Interaction Architecture

```mermaid
flowchart TD

    A["User Accesses Web Application"]

    subgraph INTERFACE["USER INTERFACE"]
        B["CattleVision AI Homepage"]
        C["Image Upload Interface"]
        D["Selected Image Preview"]
    end

    subgraph REQUEST["REQUEST HANDLING"]
        E["Submit Image"]
        F["Send Request to Backend API"]
    end

    subgraph PREDICTION["AI PREDICTION"]
        G["Backend Image Processing"]
        H["EfficientNet-B0 Inference"]
        I["Predicted Cattle Breed"]
    end

    subgraph DISPLAY["RESULT PRESENTATION"]
        J["Receive Prediction"]
        K["Display Classification Result"]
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

    classDef blue fill:#082F55,stroke:#3B82F6,color:#FFFFFF,stroke-width:1.5px

    class A,B,C,D,E,F,G,H,I,J,K blue

    style INTERFACE fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style REQUEST fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style PREDICTION fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style DISPLAY fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF

    linkStyle default stroke:#3B82F6,stroke-width:1.8px
```

### User Interaction Workflow

| Stage | User Interaction | System Response |
|---|---|---|
| 01 | Opens the application | Loads the frontend interface. |
| 02 | Selects a cattle image | Accepts the selected image. |
| 03 | Submits the image | Sends the image to the backend API. |
| 04 | Waits for processing | Backend performs model inference. |
| 05 | Receives prediction | Displays the predicted cattle breed. |

### User Journey Sequence Diagram

```mermaid
sequenceDiagram
    autonumber

    actor User
    participant UI as Web Interface
    participant API as Backend API
    participant AI as AI Model

    User->>UI: Open CattleVision AI
    UI-->>User: Display application interface
    User->>UI: Select cattle image
    UI-->>User: Display selected image
    User->>UI: Submit image for prediction
    UI->>API: Upload image
    API->>AI: Process image using EfficientNet-B0
    AI-->>API: Return predicted breed
    API-->>UI: Send prediction result
    UI-->>User: Display cattle breed prediction
```

### Application Deployment

| Layer | Platform | Purpose |
|---|---|---|
| Frontend | Vercel | Hosts the user-facing web application. |
| Backend | Render | Hosts the image processing and inference API. |
| Deep Learning | PyTorch | Executes the trained EfficientNet-B0 model. |

---

---

## Applications & Real-World Use Cases

CattleVision AI demonstrates how computer vision and deep learning can be applied to Indian livestock identification.

By providing image-based cattle breed predictions, the application can support users who require accessible breed identification without depending entirely on specialized visual expertise.

### Potential Applications

| Application Area | Use Case |
|---|---|
| Agriculture & Dairy Farming | Assisting farmers with preliminary cattle breed identification. |
| Livestock Management | Supporting image-based cattle classification workflows. |
| Veterinary Services | Providing an AI-assisted reference for supported cattle breeds. |
| Agricultural Research | Supporting research involving Indian cattle breed classification. |
| Educational Institutions | Demonstrating practical applications of computer vision and deep learning. |
| Digital Livestock Platforms | Providing a foundation for integrating automated breed identification into livestock applications. |

### Real-World Application Workflow

```mermaid
flowchart TD
    A["Cattle Image"]

    subgraph USERS["POTENTIAL USERS"]
        B["Farmers"]
        C["Veterinary Professionals"]
        D["Agricultural Researchers"]
        E["Students and Institutions"]
    end

    subgraph SYSTEM["CATTLE VISION AI"]
        F["Image Upload"]
        G["Deep Learning Inference"]
        H["18-Breed Classification"]
    end

    subgraph OUTPUT["APPLICATION OUTPUT"]
        I["Predicted Cattle Breed"]
        J["AI-Assisted Identification"]
    end

    A --> F
    B --> A
    C --> A
    D --> A
    E --> A

    F --> G
    G --> H
    H --> I
    I --> J

    classDef blue fill:#082F55,stroke:#3B82F6,color:#FFFFFF,stroke-width:1.5px

    class A,B,C,D,E,F,G,H,I,J blue

    style USERS fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style SYSTEM fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style OUTPUT fill:#071B33,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF

    linkStyle default stroke:#3B82F6,stroke-width:1.8px
```

### Project Impact

- Simplifies preliminary identification of supported Indian cattle breeds.
- Demonstrates practical implementation of deep learning in agriculture.
- Makes image-based breed classification accessible through a web application.
- Establishes a foundation for future AI-powered livestock management solutions.

### Scope and Limitations

CattleVision AI currently supports 18 selected Indian cattle breeds. Its predictions are limited to the categories represented by the trained classification model.

The system should be treated as an AI-assisted identification tool rather than a replacement for expert veterinary or livestock assessment.

---
