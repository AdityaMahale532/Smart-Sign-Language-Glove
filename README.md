# 🧤 BiGlove – Smart Sign Language Glove for Speech Assistance

**Breaking Communication Barriers Through AI, IoT, and Regional Language Speech Assistance**

BiGlove is an AI-powered smart wearable glove designed to assist communication between people with hearing or speech impairments and those who do not understand sign language. It captures hand and finger movements using flex sensors and an IMU sensor, recognizes gestures using on-device machine learning, and converts recognized signs into meaningful text and Marathi speech.

The system combines **embedded hardware, wireless communication, edge AI, dynamic gesture recognition, and an Android application** to provide an accessible and portable communication solution.

---

## 🎥 Working Demo

> **Project demonstration video will be added here.**

<!-- Add your GitHub video link here after uploading the demo -->

---

## 📌 Project Overview

Traditional communication barriers can make everyday interactions difficult for people who rely on sign language, especially when the other person does not understand it.

BiGlove aims to reduce this communication gap through a wearable glove that captures hand movements and translates recognized gestures into digital text and speech.

The glove communicates wirelessly with an Android application, where gestures are processed and translated into understandable outputs. It also supports Marathi text-to-speech, English subtitles, dynamic gesture recognition, custom gesture training, and AI-assisted sentence reconstruction.

### Key Objectives

- Develop a wearable glove capable of detecting finger movements.
- Recognize predefined static and dynamic hand gestures.
- Convert recognized gestures into meaningful text.
- Generate Marathi speech using offline Text-to-Speech.
- Provide an Android application for real-time translation and monitoring.
- Enable users to train custom gestures directly through the mobile application.
- Improve communication accessibility through AI-assisted sentence construction.

---

## ✨ Key Features

### 1. Real-Time Gesture Recognition
- Captures finger movements using five flex sensors.
- Uses an MPU-6050 IMU to track wrist orientation and motion.
- Recognizes 11 core classes, including 10 active gestures and one idle class.
- Processes gesture data through an on-device recognition pipeline.

### 2. Marathi Text-to-Speech
- Displays recognized output in Marathi Devanagari script.
- Provides English subtitles.
- Uses Android's native TextToSpeech engine.
- Supports offline Marathi speech output.

### 3. AI-Powered Sentence Reconstruction
- Accumulates recognized signs using the Sign Bucket mechanism.
- Converts fragmented sign words into grammatically meaningful sentences.
- Uses cloud AI-based sentence generation.
- Supports four conversational tone profiles:
  - General
  - Formal
  - Casual
  - Emergency (SOS)

### 4. Dynamic Gesture Recognition
- Uses Dynamic Time Warping (DTW) for recognizing dynamic hand movements.
- Implements a memory-efficient rolling-column approach.
- Supports gestures involving movement over time.

### 5. Custom Gesture Training – Gesture Studio
- Allows users to record new gestures through the Android application.
- Uses a countdown and sensor sampling process.
- Stores custom gesture prototypes on the phone.
- Enables custom gesture recognition without retraining the complete built-in model.

### 6. Stop Sentinel
- Provides a dedicated mechanism to identify the Stop gesture.
- Prioritizes sentence completion over normal gesture recognition.
- Prevents accidental speech generation when the sentence bucket is empty.

### 7. Hardware Diagnostics
- Displays live flex sensor readings.
- Monitors IMU sensor values.
- Shows wireless connection and packet information.
- Helps observe the hardware response during operation.

---

## 🏗️ System Architecture

BiGlove follows a multi-layer architecture consisting of hardware sensing, embedded processing, wireless communication, mobile edge-AI processing, and speech generation.

```text
       HAND / FINGER MOVEMENTS
                 |
                 ▼
       ┌─────────────────────┐
       │   SMART GLOVE       │
       │                     │
       │  5 Flex Sensors     │
       │  MPU-6050 IMU       │
       └─────────┬───────────┘
                 |
                 ▼
       ┌─────────────────────┐
       │    ESP32 MCU        │
       │ Sensor Acquisition  │
       │ Filtering & Sampling│
       └─────────┬───────────┘
                 |
                 ▼
       ┌─────────────────────┐
       │     BLE 4.2         │
       │ Wireless Data       │
       │ Transmission        │
       └─────────┬───────────┘
                 |
                 ▼
       ┌─────────────────────┐
       │   ANDROID APP       │
       │ Kotlin + Compose    │
       └─────────┬───────────┘
                 |
                 ▼
       ┌─────────────────────┐
       │  GESTURE DETECTION  │
       │                     │
       │ Static ML Model     │
       │ Dynamic DTW         │
       │ Stop Sentinel       │
       └─────────┬───────────┘
                 |
                 ▼
       ┌─────────────────────┐
       │  SIGN BUCKET        │
       │ Gesture Accumulation│
       └─────────┬───────────┘
                 |
                 ▼
       ┌─────────────────────┐
       │ AI SENTENCE         │
       │ RECONSTRUCTION      │
       │ (Cloud AI)          │
       └─────────┬───────────┘
                 |
                 ▼
       ┌─────────────────────┐
       │   OUTPUT            │
       │ Marathi Text        │
       │ English Subtitles   │
       │ Marathi Speech      │
       └─────────────────────┘
```

---

## 🔩 Hardware Components

| Component | Purpose |
|---|---|
| ESP32-DEVKITV1 | Main microcontroller for sensor acquisition and wireless communication |
| Flex Sensors (5) | Detect bending of the five fingers |
| MPU-6050 IMU | Measures acceleration and angular velocity |
| 10 kΩ Resistors | Used in flex sensor voltage divider circuits |
| Li-ion Battery | Supplies power to the wearable system |
| Buck Converter | Provides regulated power to the circuit |
| Spandex Glove | Wearable base for mounting sensors and electronics |

---

## 💻 Software & Technologies

| Technology | Application |
|---|---|
| Embedded C++ | ESP32 firmware development |
| Arduino IDE | Firmware compilation and uploading |
| ESP-IDF / FreeRTOS | Embedded system development and task management |
| ESP32 BLE | Wireless communication |
| Python | Dataset processing and model development |
| Scikit-learn | Machine learning workflow |
| TensorFlow Lite | Compact mobile model deployment |
| Kotlin | Android application development |
| Jetpack Compose | Android user interface |
| Android TextToSpeech | Offline Marathi speech generation |
| Groq Cloud AI API | AI-assisted sentence reconstruction |

---

## ⚙️ Working Principle

The BiGlove system works through the following steps:

**Step 1 – Sensor Data Acquisition**

Five flex sensors capture the bending of individual fingers. The MPU-6050 captures wrist acceleration and rotational movement.

**Step 2 – Embedded Processing**

The ESP32 reads the sensor values using its ADC and I2C interfaces. It performs signal sampling, oversampling, and filtering to prepare the sensor data.

**Step 3 – Wireless Communication**

The processed sensor information is transmitted to the Android application through Bluetooth Low Energy (BLE 4.2).

**Step 4 – Gesture Recognition**

The Android application processes the incoming sensor data using its gesture recognition pipeline. Static gestures are classified using an on-device machine learning model, while dynamic gestures are handled using Dynamic Time Warping (DTW).

**Step 5 – Gesture Accumulation**

Recognized gestures are added to the Sign Bucket. The Stop Sentinel helps determine when the user has completed the intended input.

**Step 6 – AI Sentence Reconstruction**

The accumulated sign concepts can be sent to the cloud AI service to generate grammatically meaningful sentences in the selected conversational tone.

**Step 7 – Speech and Text Output**

The final output is displayed in Marathi and English. Marathi speech is generated using Android's native offline TextToSpeech engine.

---

## 🧠 Algorithms Used

### 1. Machine Learning-Based Gesture Classification
An on-device classification pipeline recognizes the predefined gesture classes using extracted sensor features.

### 2. Dynamic Time Warping (DTW)
DTW compares time-series sensor sequences to recognize gestures involving movement. The implementation uses a rolling-column approach to reduce memory requirements.

### 3. Nearest-Centroid Classification
A weighted Euclidean nearest-centroid approach is used for recognizing custom gestures recorded through Gesture Studio.

### 4. AI-Based Sentence Reconstruction
A cloud AI language model converts accumulated sign concepts into more natural sentences using different conversational tone profiles.

---

## 📊 Performance & Testing

The following figures are reported in the project's technical report and experimental evaluation.

| Parameter | Reported Result |
|---|---:|
| Core Gesture Classes | 11 |
| Cross-Validation Accuracy | 99.19% |
| Edge Recognition Latency | Under 15 ms |
| BLE Communication | 10–20 Hz |
| Battery Backup | Approximately 14.2 hours |
| Prototype Weight | Approximately 113 g |
| Custom Gesture Training | Supported |
| Offline Marathi TTS | Supported |

*Note: These are prototype evaluation results reported in the project documentation. Actual performance may vary with hardware, environment, and testing conditions.*

---

## 📱 Application Modules

The Android application provides the following major modules:

- **Live Translation:** Displays recognized gestures and translated text.
- **Device Screen:** Shows live sensor readings and hardware diagnostics.
- **Gesture Studio:** Allows users to record and train custom gestures.
- **Sign Bucket:** Accumulates recognized signs for sentence construction.
- **Tone Selection:** Provides General, Formal, Casual, and Emergency output profiles.
- **Speech Output:** Generates Marathi voice output with English subtitles.

---

## 🌍 Applications

- Everyday communication assistance for deaf and speech-impaired individuals.
- Communication support in hospitals and healthcare environments.
- Accessibility support in educational institutions.
- Interaction with family members, friends, and the general public.
- Demonstration and learning of sensor-based sign language recognition systems.

---

## ⚠️ Current Project Scope & Limitations

BiGlove is a working prototype with a defined recognition scope.

- Supports 10 active predefined gestures and one idle class.
- Does not provide a complete dictionary of all sign language words.
- Does not currently support facial expression or lip movement recognition.
- Uses one glove rather than complete two-hand skeletal tracking.
- Cloud-based sentence reconstruction requires internet connectivity.
- Offline Marathi TextToSpeech is available for speech output.
- The prototype is not designed for waterproof or submersible operation.

---

## 🚀 Future Scope

- Expand the gesture vocabulary to support more signs.
- Improve recognition across different users and hand sizes.
- Introduce support for additional Indian regional languages.
- Explore two-hand gesture recognition.
- Improve sentence generation and contextual understanding.
- Develop more advanced accessibility and communication features.
- Further optimize hardware size, comfort, and power consumption.

---

## 🛠️ Getting Started

### Hardware Setup
1. Assemble the five flex sensors on the glove.
2. Connect the flex sensors to the ESP32 using the voltage divider circuits.
3. Connect the MPU-6050 IMU through the I2C interface.
4. Connect the battery and buck converter to the power subsystem.
5. Verify sensor readings and hardware connections.

### Firmware Setup
1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Configure the required sensor and BLE libraries.
4. Open the ESP32 firmware project.
5. Select the appropriate ESP32 board and COM port.
6. Upload the firmware to the ESP32.

### Android Application Setup
1. Install Android Studio.
2. Open the Android application project.
3. Allow Gradle to synchronize the project dependencies.
4. Configure the required cloud API credentials securely if using cloud sentence reconstruction.
5. Build and run the application on a compatible Android device.
6. Pair the application with the BiGlove using BLE.

*The exact build commands and configuration depend on the repository's final folder structure.*

---

## 🔐 Security Note

- Do not upload API keys, passwords, or private credentials to GitHub.
- Store cloud API credentials securely.
- Avoid committing personal data or private testing datasets.

---

## 👨‍💻 Project Information

**Project Name:** BiGlove – Smart Sign Language Glove for Speech Assistance

**Project Domain:** Artificial Intelligence | Machine Learning | Internet of Things | Embedded Systems | Android Development

**Project Type:** Hardware + Software Integrated Engineering Project

---

## 🤝 Acknowledgement

This project represents the integration of embedded systems, sensor technology, machine learning, wireless communication, and mobile application development to create an assistive communication solution.

---

## ⭐ Support

If you find this project interesting, consider giving this repository a ⭐ on GitHub.

**BiGlove – Making Communication More Accessible, One Gesture at a Time.**
---
---

## 📸 Project Gallery

### 1. Hardware Prototype
![BiGlove Prototype](prototype.png)

### 2. Circuit Interface
![Circuit Interface](circuit%20interface%20.jpeg)

### 3. Hardware Simulation
![Hardware Simulation](simulation.jpeg)


### 4. Working Module

[▶ Watch BiGlove Working Demo](working%20module.mp4)


---


