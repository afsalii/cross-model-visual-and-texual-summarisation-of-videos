🎥 Cross-Modal Visual–Textual Video Summarization
🔍 Overview

Videos contain rich information across multiple modalities such as visuals, audio, and text. Traditional summarization methods often rely on only one modality, leading to incomplete understanding.

This project implements a cross-modal approach that:

Extracts visual features from video frames

Converts audio to text using speech recognition

Uses language models to generate a coherent textual summary

🚀 Features

🎞️ Video frame extraction

🔊 Speech-to-text transcription

🧠 Cross-modal understanding (vision + text)

📝 Automatic video summary generation

📓 Notebook-based implementation for easy experimentation

🛠️ Tech Stack

Python

Jupyter Notebook

OpenCV – frame extraction

Whisper / Speech Recognition – audio transcription

Transformers (Hugging Face) – text summarization

NumPy / Pandas – data handling

🧠 Methodology

Video Input

Load video file

Visual Processing

Extract frames at fixed intervals

Audio Processing

Convert audio to text using ASR

Cross-Modal Fusion

Combine visual context with transcribed text

Summarization

Generate a concise natural-language summary
