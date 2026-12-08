# Smartphone-Enabled Wearable Device for Early Detection of Cystic Fibrosis

## Problem Statement

Cystic Fibrosis (CF) is an inherited genetic disorder that primarily affects the respiratory and digestive systems. Early identification and continuous health monitoring play an important role in managing the condition and improving patient care. However, conventional cystic fibrosis evaluation involves specialized clinical procedures and diagnostic facilities, which may limit accessibility and convenience for individuals requiring regular monitoring.

One of the important clinical indicators used in cystic fibrosis evaluation is the chloride concentration in sweat. Elevated sweat chloride levels can indicate a possible risk of cystic fibrosis and are assessed through established clinical testing procedures.

There is a need to explore an integrated technology-based approach that combines wearable biomarker sensing, artificial intelligence, and mobile health applications to support accessible preliminary screening and monitoring.

Our project aims to address this need by developing a smartphone-enabled wearable device that collects sweat biomarker data, processes the readings using an ESP32 microcontroller, and applies machine learning techniques to generate preliminary cystic fibrosis risk assessments through an Android application.

## Description

The **Smartphone-Enabled Wearable Device for Early Detection of Cystic Fibrosis** is an integrated healthcare technology project that combines wearable sensor technology, Internet of Things (IoT), Artificial Intelligence (AI), and Machine Learning (ML) to support preliminary cystic fibrosis risk screening.

The proposed system uses a suitable sweat chloride sensing unit integrated with an ESP32 microcontroller to acquire relevant biomarker measurements. The collected sensor readings are processed and transmitted wirelessly to an Android smartphone through Bluetooth communication.

A machine learning model developed using relevant datasets and clinical reference information analyses the available parameters and generates a preliminary risk classification.

The Android application acts as the central monitoring interface, allowing users to view sensor measurements, AI-generated assessment results, and previous monitoring records through a user-friendly dashboard.

### System Architecture

The following architecture illustrates the interaction between the wearable hardware, communication system, mobile application, and machine learning model.

```mermaid
flowchart TD
    A["Wearable Sweat Chloride Sensor"]
    B["ESP32 Microcontroller"]
    C["Bluetooth Communication"]
    D["Android Application"]
    E["Data Preprocessing"]
    F["Machine Learning Model"]
    G["Preliminary CF Risk Classification"]
    H["Mobile Monitoring Dashboard"]

    A -->|"Biomarker measurements"| B
    B -->|"Sensor readings"| C
    C -->|"Wireless data transfer"| D
    D --> E
    E --> F
    F --> G
    G -->|"Assessment results"| H
    D -->|"Sensor readings and history"| H
```

### Project Modules

**1. Wearable Biomarker Sensing and Smartphone Data Acquisition**

This module focuses on selecting suitable sensors, designing the wearable prototype, integrating the sensors with the ESP32 microcontroller, acquiring biomarker measurements, and transmitting the collected data to a smartphone using Bluetooth.

**2. AI-Based Cystic Fibrosis Risk Screening**

This module involves collecting relevant datasets, preprocessing the data, extracting important features, developing machine learning classification models, and evaluating their performance for preliminary cystic fibrosis risk assessment.

**3. Mobile Diagnostic Interface and Clinical Validation**

This module focuses on developing an Android application to display sensor readings and AI-generated results. It also includes clinical literature review, establishing a validation framework, prototype testing, and project documentation.

The proposed system is intended as a preliminary screening and monitoring support prototype. It does not replace laboratory-based sweat chloride testing, genetic testing, or professional clinical diagnosis.

## Key Features

- **Wearable Biomarker Sensing:** Collects sweat chloride measurements using an appropriate sensing unit integrated into a wearable prototype.
- **ESP32-Based Data Acquisition:** Uses an ESP32 microcontroller to acquire and process sensor readings.
- **Wireless Data Transmission:** Transfers collected biomarker measurements to an Android smartphone through Bluetooth communication.
- **Dataset Preprocessing:** Processes relevant cystic fibrosis datasets and extracts meaningful features for machine learning.
- **AI-Based Risk Classification:** Applies machine learning algorithms to analyse relevant parameters and generate preliminary cystic fibrosis risk assessments.
- **Performance Evaluation:** Evaluates machine learning models using appropriate classification metrics such as accuracy, precision, recall, F1-score, and confusion matrix.
- **Smartphone Monitoring Dashboard:** Displays sensor measurements, preliminary risk assessment results, and monitoring information through an Android application.
- **Clinical Validation Framework:** Uses clinical literature and appropriate reference measurements to establish a framework for evaluating the prototype.

## Technologies Used

- **Programming Languages:** Python, C/C++, Kotlin/Java.
- **Hardware Platform:** ESP32 microcontroller and suitable sweat chloride sensing components.
- **Wireless Communication:** Bluetooth.
- **Machine Learning:** Scikit-learn.
- **Data Processing:** Pandas and NumPy.
- **Data Visualization:** Matplotlib.
- **Mobile Application Development:** Android SDK and Android development frameworks.
- **Machine Learning Algorithms:** Logistic Regression, Decision Tree, Random Forest, and Support Vector Machine (SVM), subject to model evaluation.

## Tools Used

- **Arduino IDE:** ESP32 programming, sensor interfacing, and hardware testing.
- **Android Studio:** Development and testing of the Android mobile application.
- **Visual Studio Code:** Code development and project file management.
- **Google Colab / Jupyter Notebook:** Dataset preprocessing, feature extraction, model training, and evaluation.
- **Git:** Source code version control.
- **GitHub:** Project repository management, collaboration, and documentation.
- **Google Scholar:** Research paper collection and clinical literature review.

## Team Members

| Student | Name | Roll Number | Responsibility |
|---|---|---|---|
| Student 1 | MONISHA S | 7376252BT162 | Sensor selection, wearable design, hardware connections and ESP32 integration |
| Student 2 | JEEVIKA R | 7376252BT140 | Sensor data acquisition, Bluetooth communication and smartphone data transmission |
| Student 3 | JANANI S | 7376252BT138 | Dataset collection, preprocessing and feature extraction |
| Student 4 | SWETHA M | 7376252BT209 | ML model development, risk classification and model evaluation |
| Student 5 | NITHIN K | 7376252BT201 | Android application development, dashboard and Bluetooth data display |
| Student 6 | NIRANJAN S | 7376252BT262 | Clinical literature review, validation framework, testing and report generation |

## How to Run

The project is currently under development. The complete execution instructions will be added after the hardware prototype, machine learning model, and Android application have been implemented and integrated.

**Planned execution workflow:**

1. Set up the ESP32 development environment using Arduino IDE.
2. Connect the selected sweat chloride sensing unit to the ESP32 according to the hardware circuit design.
3. Upload the ESP32 program and verify sensor data acquisition.
4. Configure Bluetooth communication between the ESP32 and Android smartphone.
5. Set up the Python environment and install the required machine learning libraries.
6. Load the prepared dataset and execute the preprocessing and model training scripts.
7. Configure and run the Android application using Android Studio.
8. Connect the application to the wearable device and verify sensor data transmission.
9. Integrate the machine learning model with the application to display preliminary risk assessment results.
10. Perform system testing and evaluate the prototype using appropriate clinical reference measurements.

**Note:** Detailed installation commands, dependencies, configuration instructions, and execution steps will be updated as the development progresses.
