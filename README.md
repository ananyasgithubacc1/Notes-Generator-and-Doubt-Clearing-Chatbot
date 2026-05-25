Notes Generator and Doubt-Clearing Chatbot

This project is an AI-based study assistant that converts YouTube videos into easy-to-understand study material. Users can simply paste a video link, and the application extracts the audio, generates a transcript, creates concise notes and summaries, and even answers questions related to the video content.

Features

YouTube Audio Extraction
The app uses yt-dlp and FFmpeg to extract audio directly from YouTube videos quickly and efficiently.

Speech-to-Text Transcription
Audio is converted into accurate text transcripts using OpenAI’s Whisper model running locally.

AI-Generated Notes and Summaries
The transcript is processed using Meta’s Llama 3.3 model through the Groq API to generate short summaries and structured study notes in bullet-point format.

PDF Download Support
Generated notes can be exported as a clean and properly formatted PDF for offline studying or sharing.

Question-Answer Chatbot
Users can ask doubts or questions related to the video, and the chatbot answers using only the transcript content to keep responses relevant and context-aware.

Simple User Interface
Built with Streamlit, the application provides a clean and easy-to-use interface with tab-based navigation and custom styling.

Tech Stack
Frontend: Streamlit, Custom CSS
Backend: Python
Media Processing: yt-dlp, FFmpeg
Transcription: OpenAI Whisper (Local)
AI Model: Groq API (Llama 3.3 70B)
PDF Generation: FPDF2
