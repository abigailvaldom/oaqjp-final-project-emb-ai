# Emotion Detector

A web application built with Flask and Watson NLP to detect emotions (`anger`, `disgust`, `fear`, `joy`, and `sadness`) and identify the dominant emotion from input text.

## Project Structure

- `EmotionDetection/`: Python package containing the emotion detection logic (`emotion_detection.py`) and package initialization (`__init__.py`).
- `server.py`: Flask application serving the web interface (`/`) and emotion analysis endpoint (`/emotionDetector`).
- `templates/index.html`: Frontend interface for submitting text and viewing emotion analysis results.
- `test_emotion_detection.py`: Unit tests validating dominant emotion detection across sample statements.

## Running the Application

1. Start the Flask server:
   ```bash
   python3 server.py
