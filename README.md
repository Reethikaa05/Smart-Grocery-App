# 📱 Smart Grocery App
### Offline OCR + On-Device LLM Powered Recipe Generator

## 🧾 Overview
The Smart Grocery App is an offline, AI-powered Android application that transforms handwritten grocery lists into structured ingredients and suggests recipes using an on-device LLM.
Everything runs locally, ensuring privacy, speed, and reliability even without an internet connection.

## ✨ Features
### 🔍 1. On-Device OCR (Offline)
- Capture handwritten grocery lists using the camera
- Run OCR using a local ML Kit or TFLite model
- Pre-processing includes rotation, noise correction, and brightness adjustments
- Extract text entirely offline

### 🧂 2. Smart Ingredient Structuring
- Convert raw OCR text into structured items
- Automatically extract: Item Name, Quantity, Unit
- Users can edit/modify extracted ingredients in the UI

### 🤖 3. On-Device Recipe Generation (Local LLM)
- Uses a quantized lightweight LLM stored inside the app
- Generates recipes from ingredient lists
- Runs on background threads using Kotlin Coroutines
- Outputs predictable JSON format for rendering

### 📱 4. Modern Jetpack Compose UI
- Intuitive and responsive design
- Camera preview + cropping
- Editable ingredient list view
- Recipe cards with ingredients & step-by-step instructions

### 🔐 5. Secure Local Storage
- Stores previous scans and generated recipes
- Uses Android Keystore for encryption
- No data leaves the device

## 🏗️ Architecture
- MVVM
- Repository Pattern
- Use Cases
- Jetpack Compose
- Coroutines + StateFlow
- Hilt Dependency Injection

## 🧠 Technology Stack
| Layer                | Technologies                  |
| -------------------- | ----------------------------- |
| **Language**         | Kotlin                        |
| **UI Framework**     | Jetpack Compose               |
| **State Management** | ViewModel + StateFlow         |
| **OCR**              | ML Kit / TFLite               |
| **Local LLM**        | Quantized GGUF / TFLite model |
| **Storage**          | Room / Encrypted Shared Prefs |
| **Security**         | Android Keystore              |
| **Async**            | Kotlin Coroutines             |


## Screenshot

<img src="https://github.com/user-attachments/assets/1a3544bf-caf3-4f67-b33d-7fdf935057ff" width="300" height="650">

### Examples Generation Text

These are some parameters to obtain recommendations:
* **Add some basic ingredients.**
* **Choose types of food.**
* **Choose Region**
* **Choose the output language**

<img src="https://github.com/user-attachments/assets/e8115696-03d1-4462-8b01-d7e56354ab73" width="300" height="650">

The app will show three options with the following information:
* **Name**
* **Calories**
* **Ingredients**
* **Instructions**
* **Videos**
* **References**

<img src="https://github.com/jggomez/RecipeRecommenderGeminiAndroid/assets/661231/25137b9b-86b9-42c5-8aa6-e8b52a485009" width="300" height="650">

Output Options:

<img src="https://github.com/jggomez/RecipeRecommenderGeminiAndroid/assets/661231/fc515124-81e1-4db7-8a57-960f09a9c57a" width="300" height="650">

Output Options in another language:

<img src="https://github.com/jggomez/RecipeRecommenderGeminiAndroid/assets/661231/2293c2cb-bb97-4231-8ad4-0ad205c4ad4d" width="300" height="650">

### Examples Prompt Multimodal

There is also a parameter to send an image and get recommendations based on it:

<img src="https://github.com/user-attachments/assets/6ae7c914-7894-427d-8d96-75c684dae304" width="300" height="650">

### Examples Chat

You can `chat` with a chef, ask for help cooking, and ask about specific recipes:

<img src="https://github.com/user-attachments/assets/eb4854df-2017-4df9-b307-100e5b84f72e" width="300" height="650">
<img src="https://github.com/user-attachments/assets/80b1df2b-7a56-469e-ae7d-85d3a4d78ce8" width="300" height="650">

### Examples Chat with a chef using `Functions Calling`

**You can `chat` with a chef using `Functions Calling`**. Function calling helps you connect generative models to external systems so that the generated content includes the most up-to-date and accurate information. This time this API is called `(https://themealdb.com/api/json/v1/1/filter.php?a=)`

<img src="https://github.com/user-attachments/assets/60cc2701-b40e-4070-9133-0241e740c328" width="300" height="650">

### Examples Prompt Multimodal

Additionally, you can get a `summary` of a video

<img src="https://github.com/jggomez/RecipeRecommenderGeminiAndroid/assets/661231/f893af2d-370d-489e-8286-f666c3d3b81f" width="300" height="650">

### LLM on Device with MediaPipe

Now you can run an LLM on your mobile with [MediPipe](https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference)

<img src="https://github.com/user-attachments/assets/3de579fe-3494-4ddc-9fad-3d4b2b44587d" width="300" height="650">


## 🤝 Contribution

Contributions and feature requests are welcome!
