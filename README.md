<div align="center">

# Intelligent Betel Leaf Management App

**A Flutter mobile app that uses on-device AI models to help betel farmers detect diseases and pests, grade leaf quality and predict yield, even without an internet connection.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge)

</div>

---

## Overview

This app is part of our final-year research project **R62-IT-062 – Intelligent Betel Leaf Management System** at SLIIT. Betel farmers in Sri Lanka often lose income to leaf diseases, pests and inconsistent quality grading. The app puts four machine learning models directly on the phone, so farmers can check their crop in the field without relying on mobile data.

## Features

| Module | What it does |
|---|---|
| Disease detection | Identifies common betel leaf diseases from a photo |
| Pest detection | Detects insect damage on leaves |
| Quality grading | Grades leaves to support fair pricing |
| Yield prediction | Estimates expected harvest |

All models run **offline** using ONNX Runtime and are bundled with the app.

## Tech Stack

- Flutter and Dart
- ONNX Runtime for on-device inference
- Model training notebooks (Python, Jupyter)

## Getting Started

```bash
flutter pub get
flutter test
flutter run
```

Model files are listed in `pubspec.yaml` and loaded by the services in `lib/services/`.

## Related

- Research website: [betel-ai-research-website](https://github.com/SThathsara-u/betel-ai-research-website)

## Author

**Saveen Thathsara**, member of the R62-IT-062 research group, SLIIT
[GitHub](https://github.com/SThathsara-u) · [LinkedIn](https://www.linkedin.com/in/saveen-thathsara-715a5b21a)
