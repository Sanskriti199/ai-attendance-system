# 🤖 AI-Powered Attendance System

### Smart Biometric Attendance Using Face Recognition & Voice Verification

An intelligent attendance management system that combines **facial recognition and voice verification** to provide dual-modality biometric authentication, automate attendance recording, and reduce proxy attendance.

<p align="center">
  <a href="https://smartclass-three.vercel.app/"><strong>🌐 Live Demo</strong></a>
  &nbsp; • &nbsp;
  <a href="https://github.com/Sanskriti199/SmartClass-Frontend"><strong>🎨 Frontend Repository</strong></a>
</p>

---

## 🌐 Live Application

| Resource | Link |
|---|---|
| Live Application | [SmartClass AI Attendance](https://smartclass-three.vercel.app/) |
| Frontend Repository | [SmartClass-Frontend](https://github.com/Sanskriti199/SmartClass-Frontend) |

> The deployed interface is the frontend of the SmartClass AI Attendance System.

## 📌 About the Project

The **AI-Powered Attendance System** is a biometric attendance management platform designed to make classroom attendance more secure, intelligent, and automated.

Unlike traditional attendance systems, it combines two biometric authentication methods:

- **Face Recognition:** Identifies registered students using facial features.
- **Voice Verification:** Verifies students through voice-based speaker recognition.

The system integrates an interactive Streamlit application, dedicated face and voice processing pipelines, and Supabase for cloud-based data management. Streamlit handles the user interface and application logic, while the Supabase Python client manages database operations.

By combining these technologies, the application provides a dual-modality identity verification workflow before recording attendance.

## ✨ Key Features

| Feature | Description |
|---|---|
| 👤 Face Recognition | Detects and recognizes registered students using facial recognition models |
| 🎙️ Voice Verification | Performs speaker verification using voice embeddings |
| 🔐 Dual-Modality Authentication | Combines face and voice verification for identity validation |
| 📋 Automated Attendance | Records attendance after successful authentication |
| 👨‍🎓 Student Enrollment | Supports student registration and biometric enrollment |
| 👨‍🏫 Teacher Dashboard | Enables teachers to manage subjects, students, and attendance records |
| 🗄️ Cloud Database | Uses Supabase for student and attendance data management |
| 🎨 Interactive UI | Provides a Streamlit-based interface for students and teachers |

## 🧠 Biometric Authentication

### 1. Face Recognition

The face recognition pipeline uses computer vision and facial recognition libraries to identify registered students.

**Technologies:** dlib, face_recognition_models, NumPy.

### 2. Voice Verification

The voice verification pipeline processes audio input and uses speaker embeddings to verify a student's voice.

**Technologies:** Librosa, Resemblyzer.

### 3. Dual-Modality Verification

Both biometric pipelines contribute to identity validation, adding another layer of authentication beyond conventional attendance methods.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit, HTML, CSS |
| Backend | Streamlit application logic |
| Computer Vision | dlib |
| Face Recognition | face_recognition_models, dlib |
| Voice Processing | Resemblyzer, Librosa |
| Machine Learning | Scikit-learn |
| Data Processing | NumPy, Pandas |
| Database | Supabase |
| Security | bcrypt |
| Image Processing | Pillow |
| QR Code Generation | Segno |
| Package Management | Setuptools |

## 📦 Main Dependencies

| Dependency | Purpose |
|---|---|
| `streamlit` | Interactive application interface |
| `dlib-bin` | Facial landmark and face processing |
| `face_recognition` | Face detection and recognition |
| `face_recognition_models` | Pre-trained face recognition models |
| `resemblyzer` | Speaker embeddings and voice verification |
| `librosa` | Audio processing and feature extraction |
| `scikit-learn` | Machine learning utilities |
| `numpy` | Numerical computation |
| `pandas` | Data manipulation and processing |
| `supabase` | Cloud database integration |
| `bcrypt` | Password hashing |
| `pillow` | Image processing |
| `segno` | QR code generation |
| `setuptools` | Python package management |

---

## 🏗️ System Architecture

The application follows a modular architecture in which the frontend communicates with backend services and two independent biometric processing pipelines. The verification results are handled by the Flask REST API, while Supabase manages the application's cloud data.


flowchart TD
    A["Streamlit User Interface"] --> B["User Authentication"]
    B --> C["Student / Teacher Workflow"]

    C --> D["Student Enrollment"]
    C --> E["Attendance Management"]

    D --> F["Face Enrollment"]
    D --> G["Voice Enrollment"]

    E --> H["Face Recognition Pipeline"]
    E --> I["Voice Recognition Pipeline"]

    H --> J["dlib + face_recognition_models"]
    I --> K["Librosa + Resemblyzer"]

    J --> L["Face Matching"]
    K --> M["Voice Matching"]

    L --> N["Attendance Review"]
    M --> N

    N --> O["Confirm & Save"]
    O --> P["Supabase Database"]

    P --> Q["Student Dashboard"]
    P --> R["Teacher Dashboard"]


### Architecture Components

| Component | Responsibility |
|---|---|
| Streamlit UI | Provides the interactive application interface |
| Authentication | Handles user access and authentication workflows |
| Face Recognition Pipeline | Processes facial input and recognizes registered students |
| Voice Verification Pipeline | Processes audio and verifies speaker identity |
| Dual-Modality Verification | Combines the face and voice verification results |
| Attendance Management | Processes and records attendance information |
| Supabase | Provides cloud-based storage and data management |

### End-to-End Workflow

1. **User Access:** Students and teachers interact with the application through the Streamlit interface.
2. **Student Enrollment:** Student information and biometric data are registered.
3. **Voice Processing:** The voice pipeline processes audio using Librosa and Resemblyzer.
4. **Identity Verification:** The system combines the face and voice verification results.
5. **Attendance Recording:** Attendance is recorded following successful authentication.
6. **Cloud Storage:** Supabase manages student, subject, and attendance-related information.

---

## ☁️ Deployment & Infrastructure

The project uses cloud services to make the application accessible and support its backend data management.

| Platform | Purpose |
|---|---|
| **Streamlit Cloud** | Deployment of the Streamlit application |
| **Vercel** | Hosting of the web frontend |
| **Supabase** | Cloud database and data management |

## 💡 What Makes This Project Interesting?

- Combines two biometric modalities instead of relying on a single authentication method.
- Integrates computer vision with speaker verification.
- Integrates face and voice recognition pipelines within a single Streamlit application.
- Demonstrates practical applications of AI and machine learning in educational environments.
- Integrates cloud database management with an interactive application interface.
- Automates attendance workflows while aiming to reduce proxy attendance.

## 🔮 Future Enhancements

- Improve biometric verification robustness under different environmental conditions.
- Introduce advanced attendance analytics and reporting.
- Expand support for additional biometric authentication methods.
- Enhance student performance and attendance visualization.
- Improve scalability for larger classroom environments.

---

<p align="center">
  <strong>SmartClass — Making Classroom Attendance Smarter with AI.</strong>
</p>
