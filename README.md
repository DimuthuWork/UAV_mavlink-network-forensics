# 🚁 UAV MAVLink Network Forensics & Command Injection and Replay Attack Detection

**PCAP-to-CSV Conversion, Network Forensics, and Machine Learning-Based UAV Traffic Analysis**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![MAVLink](https://img.shields.io/badge/Protocol-MAVLink-green.svg)](https://mavlink.io/en/)
[![Scapy](https://img.shields.io/badge/Packet_Analysis-Scapy-orange.svg)](https://scapy.net/)
[![Machine Learning](https://img.shields.io/badge/ML-Random_Forest_%7C_XGBoost-yellow.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](#-license)

## 📌 Project Overview

Unmanned Aerial Vehicles (UAVs) use communication protocols such as MAVLink to exchange telemetry and control messages between drones and Ground Control Stations (GCS).

Depending on the MAVLink version, configuration, and security mechanisms enabled, UAV communication may be exposed to threats such as unauthorized command injection and replay attacks.

This project focuses on **MAVLink network forensics and machine learning-based attack detection**. It provides a workflow for processing captured network traffic, extracting structured features, preparing datasets, training machine learning models, and analyzing UAV traffic for potential attacks.

The system is designed to support the investigation and classification of three traffic categories:

- **Normal (0):** Benign UAV communication.
- **Command Injection (1):** Traffic associated with unauthorized or injected commands.
- **Replay Attack (2):** Previously captured messages replayed into a communication stream.

The project is developed as a cybersecurity research component for UAV communication analysis and digital forensics.

## 🙋 My Contribution

This repository is part of a four-member final year research project at SLIIT. My part is the detection module for **command injection** and **replay attacks**:

- `ml/`: feature building, Random Forest / XGBoost training, and prediction.
- `detector_app/`: standalone desktop app that checks exported CSV files for attacks.

The PCAP-to-CSV reader that feeds this module is based on an existing project. See [Credits](#-credits).

## 🎯 Project Objectives

- Process captured UAV network traffic from PCAP files.
- Decode and extract relevant MAVLink message information.
- Convert packet data into structured CSV datasets.
- Calculate timing, sequence, and command-related features.
- Prepare labelled datasets for supervised machine learning.
- Train and compare Random Forest and XGBoost classifiers.
- Analyze packet-level predictions and potential attack events.
- Generate investigation results for further examination.

## ✨ Key Features

### 1. PCAP-to-CSV Conversion

The conversion component processes supported packet capture files, including `.pcap`, `.pcapng`, and `.cap`, and extracts structured packet information.

Key capabilities include:

- Packet capture loading and parsing.
- UDP traffic filtering based on supported configurations.
- MAVLink message decoding using the relevant parsing libraries.
- Extraction of message identifiers, sequence numbers, system IDs, component IDs, and command information.
- Export of extracted information to CSV format.

### 2. MAVLink Feature Extraction

The extracted features help describe the characteristics and behaviour of UAV communication.

| Feature | Description |
|---|---|
| `timestamp` | Capture timestamp associated with a packet. |
| `delta_time_ms` | Time difference between relevant packets in milliseconds. |
| `msg_id` | Numerical MAVLink message identifier. |
| `msg_name` | MAVLink message name, where available. |
| `seq` | MAVLink packet sequence counter. |
| `delta_seq` | Sequence difference calculated within the relevant stream. |
| `sys_id` | MAVLink source system identifier. |
| `comp_id` | MAVLink source component identifier. |
| `command_id` | MAVLink command identifier, where applicable. |
| `command_name` | Human-readable command name, where available. |
| `param1`–`param7` | Command parameters, where applicable. |
| `label` | Ground-truth class used for supervised learning. |

Feature availability depends on the capture contents and successfully decoded messages. Missing or inapplicable values should be handled during dataset preparation.

### 3. Dataset Preparation

The machine learning workflow uses structured CSV data containing extracted features and appropriate labels.

The dataset preparation process may include:

- Checking missing and invalid values.
- Verifying packet-level labels against trusted annotations or controlled attack-generation records.
- Reviewing class distributions.
- Separating training and testing data by capture file or flight/session.
- Applying class-balancing techniques to training data when justified.

**Important:** Dataset labels must be validated before they are used to train or evaluate a classifier. Synthetic or incorrectly assigned labels can lead to misleading results.

### 4. Machine Learning-Based Attack Detection

The project supports a workflow for training and evaluating supervised classification models.

**Random Forest**

Combines predictions from multiple decision trees to classify network traffic.

**XGBoost**

Builds boosted decision trees sequentially to improve the overall predictive model.

The models are intended to classify traffic into:

1. Normal
2. Command Injection
3. Replay Attack

Model performance should be evaluated using a held-out test dataset that is separated from the training data.

### 5. Forensic Analysis and Reporting

- Review packet-level predictions.
- Search attack events and filter the packets that belong to them.
- Compare results across several CSV files.
- Show the SHA-256 hash of the loaded capture file.
- Export predictions and investigation reports.

A model prediction is an analytical result, not definitive proof that an attack occurred. Findings should be interpreted alongside packet evidence, dataset labels, and other forensic information.

## 🏗️ System Architecture

```text
          UAV Network Traffic
                   |
                   v
          PCAP / PCAPNG Files
                   |
                   v
        PCAP-to-CSV Conversion
                   |
                   v
       MAVLink Parsing and Decoding
                   |
                   v
          Feature Extraction
                   |
                   v
       Dataset Validation and Labels
                   |
                   v
          Train / Test Split
                   |
                   v
       Random Forest / XGBoost
                   |
                   v
          Model Evaluation
                   |
                   v
       CSV-Based Attack Detection
                   |
                   v
       Predictions and Reports
```

The workflow separates dataset preparation and model training from the subsequent analysis of input data.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Scapy | Network packet processing |
| pymavlink | MAVLink message parsing |
| pandas | Structured data processing |
| NumPy | Numerical operations |
| scikit-learn | Machine learning and evaluation |
| XGBoost | Gradient-boosted classification |
| imbalanced-learn | Optional SMOTE-based class balancing |
| PyQt5 | Desktop graphical user interface |
| Git and GitHub | Version control and source-code management |

## 💻 Installation

### Prerequisites

Before starting, install:

- Python 3.
- Git.
- Visual Studio Code or another Python-compatible editor (optional).

### 1. Clone the repository

Open a terminal and run:

```bash
git clone https://github.com/DimuthuWork/UAV_mavlink-network-forensics.git
cd UAV_mavlink-network-forensics
```

### 2. Create a virtual environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

If Windows cannot find Python, install Python and ensure it is available from the command line.

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

## ▶️ Running the Application

### Launch the main application

```bash
python main.py
```

### Run the standalone ML detector

```bash
python detector_app/main.py
```

### Run the automated tests

```bash
python test_pipeline.py
python test_gui.py
python -m unittest test_ml_pipeline
python -m unittest test_csv_attack_check
python -m unittest test_detector_app
python -m unittest test_detector_ui
```

On a machine without a display, set `QT_QPA_PLATFORM=offscreen` first.

### Typical analysis workflow

1. Open the PCAP-to-CSV conversion component.
2. Select a supported packet capture file.
3. Execute packet extraction and MAVLink parsing.
4. Export the structured CSV file.
5. Prepare and validate labelled CSV datasets for training.
6. Train a Random Forest or XGBoost model using the supported ML interface.
7. Load the trained model into the detector.
8. Submit an appropriate CSV file for prediction.
9. Review the predictions and available evaluation or reporting outputs.

**Input limitation:** The detector accepts CSV files only. Convert PCAP files with the main application first.

**Sample data:** `normal_ml_features.csv` contains normal traffic only (label `0`). Training also needs labelled attack captures.

## 📊 Model Evaluation

Model performance should be assessed using a separate test dataset.

Recommended evaluation metrics include:

- **Accuracy:** Overall proportion of correct predictions.
- **Precision:** Proportion of predicted members of a class that are correct.
- **Recall:** Proportion of actual members of a class that are detected.
- **F1-score:** Combined measure of precision and recall.
- **Macro-F1:** Average F1-score across the target classes.
- **Confusion Matrix:** Summary of correct and incorrect class predictions.

For a fair evaluation:

- Split data by capture file or flight/session where appropriate.
- Fit preprocessing operations using training data only.
- Apply SMOTE only to the training data, if needed.
- Prevent ground-truth labels from becoming model input features.
- Evaluate Normal, Injection, and Replay separately.
- Report measured results rather than assumed performance values.

Results on the project dataset have not been published here yet.

## 🔐 Security and Research Considerations

- Use authorized datasets and controlled test environments.
- Validate attack labels against reliable ground truth.
- Protect sensitive telemetry and captured network data.
- Treat model predictions as indicators requiring investigation.
- Document known limitations, false positives, and missed attacks.
- Avoid presenting synthetic test results as real-world validation.

The detection capability depends on the quality and diversity of the dataset, the selected features, the training methodology, and the evaluation environment.

## 🚧 Current Development and Future Improvements

Potential improvements include:

- Expanding validated UAV traffic datasets.
- Improving packet-level ground-truth validation.
- Evaluating additional temporal and behavioural features.
- Comparing model performance across independent flights.
- Improving detection visualizations and reporting.
- Testing the system on previously unseen capture files.
- Documenting reproducible experimental results.

## 👨‍💻 Author

**Ekanayaka E.M.D.B.**

B.Sc. (Hons) in Information Technology  
Specialization: Cyber Security  
Sri Lanka Institute of Information Technology (SLIIT)

**GitHub:** [DimuthuWork](https://github.com/DimuthuWork)

## 🤝 Credits

The PCAP-to-CSV reader (`mavlink_core/` and `ui/`) is based on [Mavlink-Reader](https://github.com/LonathG/Mavlink-Reader) (SkyLink Analysis Pro) by Lonath Gunawardena, with changes made for this project.

## 📄 License

MIT License.

---

*Developed for academic research into UAV network forensics and machine learning-based MAVLink traffic analysis.*
