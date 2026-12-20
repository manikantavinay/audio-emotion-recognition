# Audio Emotion Recognition Project

An audio-emotion recognition Flask prototype that records a microphone sample, extracts audio features, and sends them to a trained Keras model.

## Features

- Microphone recording
- Zero-crossing, chroma, MFCC, RMS, and mel-spectrogram feature extraction
- Data augmentation
- Flask upload/result workflow
- Pretrained Keras model

## Important

`app.py` currently contains machine-specific Windows paths. Update those paths, add a portable model-loading mechanism, and provide a generated `SECRET_KEY` before deployment.

## Run Locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open the local URL printed by Flask.

## Key Files

- `app.py` - application and model pipeline
- `features.csv` - extracted training features
- `my_model.h5` - trained Keras model
- `recorded.wav` - latest recorded sample