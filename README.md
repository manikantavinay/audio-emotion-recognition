# Audio Emotion Recognition

A Flask prototype that records a short microphone sample, extracts audio features, and uses a pre-trained Keras model to predict an emotion label.

> **Status:** This repository is a prototype and is not portable as-is. The current `app.py` contains machine-specific Windows paths and expects Flask templates that are not present in the repository root. See [Known Setup Issues](#known-setup-issues) before running it.

## Features

- Capture audio from a microphone using SpeechRecognition
- Extract zero-crossing rate, chroma, MFCC, RMS, and mel-spectrogram features with librosa
- Apply noise, time-stretch, and pitch-shift augmentation to the captured sample
- Scale features and run model inference with a saved Keras model
- Display the predicted emotion through Flask templates

## Technology Stack

- Python
- Flask and Flask-WTF
- SpeechRecognition
- librosa and NumPy
- pandas and scikit-learn
- TensorFlow / Keras

## Repository Contents

```text
audio-emotion-recognition/
├── app.py           # Flask routes, feature extraction, and inference
├── features.csv     # Feature data used to fit the scaler and label encoder
├── my_model.h5      # Saved Keras model
├── recorded.wav     # Example/latest microphone recording
├── requirements.txt # Python dependencies
└── mini project.zip # Archived project files
```

The app also expects these templates, which are not present at the repository root:

```text
templates/
├── frontend.html
├── sample.html
└── home.html
```

## Prerequisites

- Python version compatible with the pinned TensorFlow/Keras dependencies
- A working microphone and audio input permissions
- Internet access for SpeechRecognition's Google recognition service
- The model, feature CSV, and template files at paths the app can access

## Installation

```bash
git clone https://github.com/manikantavinay/audio-emotion-recognition.git
cd audio-emotion-recognition
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Known Setup Issues

The current `app.py` reads `features.csv`, `my_model.h5`, and `recorded.wav` using absolute paths under a specific Windows user's Desktop. These paths will fail on other machines. Update them to repository-relative paths before running, for example by resolving files relative to `app.py` or by using configuration/environment variables.

The app renders `frontend.html`, `sample.html`, and `home.html` from Flask's `templates/` directory, but these files are not visible at the repository root. Add the templates directory (or extract and verify the appropriate files from the archive) before running the web app.

The current app also sets a hard-coded Flask `SECRET_KEY` and enables Flask debug mode. Replace the secret with a generated value stored outside source control, and disable debug mode before any deployment.

## Run (after resolving setup issues)

```bash
python app.py
```

Flask will print the local address to open in your browser. The app uses the `/` route for the landing page, `/record` to begin the recording flow, and `/result` to record and classify audio.

## How It Works

1. On startup, the app reads `features.csv`, encodes its `labels`, and fits a `StandardScaler` using a training/test split.
2. The saved Keras model is loaded from `my_model.h5`.
3. A request to `/result` records microphone audio and writes it to `recorded.wav`.
4. librosa loads a 2.5-second segment after an initial offset and calculates audio features.
5. The app scales the features, adds a dimension expected by the model, predicts a label, and renders the result.

## Limitations

- The app depends on a local microphone; uploaded audio is not currently supported.
- SpeechRecognition uses an external Google service for speech transcription, which requires network access. The transcript is printed, while the emotion prediction is based on audio features.
- Paths, model input assumptions, and the runtime environment are not configurable.
- The scaler and label encoder are fitted at app startup from the feature CSV instead of being saved alongside the model. Inference preprocessing should exactly match the model's training pipeline.
- There are no automated tests or documented model evaluation metrics in the repository.

## Suggested Improvements

- Replace absolute paths with portable configuration and add the missing templates
- Save and load the fitted scaler and label encoder used during training
- Add validation for microphone input and prediction errors
- Move the Flask secret key to environment configuration and disable debug mode by default
- Support audio file uploads and document accepted formats and duration
- Add tests for feature extraction, preprocessing, and prediction
- Document the training dataset, emotion classes, and evaluation results

## License

No license is currently specified. Add a license before redistributing or reusing this project.
