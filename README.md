# Personal AI Assistant

A personal AI assistant web application that acts as a digital representative on Chukwunonso Ikemba's professional website. The AI chatbot engages visitors in natural conversations about career background, skills, and experience using information from a resume and professional summary.

## Features

- AI-powered chat interface using OpenAI's GPT models
- Automatically captures visitor contact information
- Records unknown questions for follow-up
- Real-time notifications via Pushover
- Professional web interface built with Gradio

## How to Run

### Prerequisites
- Python 3.8+
- OpenAI API key
- Pushover account (optional, for notifications)

### Setup

1. **Install dependencies**
   ```bash
   pip install openai gradio pypdf python-dotenv requests
   ```

2. **Create `.env` file**
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   PUSHOVER_TOKEN=your_pushover_app_token
   PUSHOVER_USER=your_pushover_user_key
   ```

3. **Add your documents**
   - Place your resume PDF in `me/CHUKWUNONSO_IKEMBA_RESUME.pdf`
   - Create `me/summary.txt` with your professional summary

4. **Run the application**
   ```bash
   python app.py
   ```

The application will be available at `http://localhost:7860`