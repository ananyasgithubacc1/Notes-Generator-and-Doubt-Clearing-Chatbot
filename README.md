Notes Generator and Doubt Clearing Chatbot: 
This project is an AI-powered web app that helps you turn YouTube videos into useful study material. It extracts audio from videos, converts it into accurate text, and then uses AI to generate notes, summaries, and even answer your questions—basically acting like a personal study assistant.
Features
Audio Extraction:
Just paste a YouTube link, and the app pulls out the audio using yt-dlp and ffmpeg, keeping things fast and efficient.
Accurate Transcription (Local AI):
Uses OpenAI’s Whisper model running locally to convert audio into highly accurate text transcripts.
Smart Summaries & Notes:
With the help of Meta’s Llama 3.3 (via Groq API), the app turns long transcripts into short summaries and well-structured bullet-point notes.
PDF Export:
You can download the generated notes as a clean, well-formatted PDF instantly.
Interactive Q&A Assistant:
Ask questions about the video, and the app answers them based only on the transcript—so it stays relevant and accurate.
Simple, Clean UI:
Built using Streamlit with a tab-based layout and custom styling for a smooth user experience.
Tech Stack
Frontend: Streamlit + Custom CSS.
Backend: Python.
Media Processing: yt-dlp, FFmpeg.
Transcription: OpenAI Whisper (local).
AI Processing: Groq API (Llama 3.3 70B).
PDF Generation: FPDF2.
