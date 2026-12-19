# Emotion Detection Web Application (Embedded AI)

A Flask-based web application that performs emotion detection on text using an embedded AI NLP service (`EmotionDetection` package).

## Project Structure

- `EmotionDetection/` — Package containing emotion detection logic (`emotion_detection.py` and `__init__.py`).
- `server.py` — Flask application exposing the `/emotionDetector` endpoint and web UI.
- `test_emotion_detection.py` — Unit tests for the emotion detection module.
- `static/` and `templates/` — Frontend assets and HTML interface.

## Setup & Usage

1. Install dependencies (e.g., `flask`, `requests`).
2. Run the unit tests: `python3 test_emotion_detection.py`
3. Start the server: `python3 server.py`
