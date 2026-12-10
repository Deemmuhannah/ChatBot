# Arabic Voice Chatbot

A voice assistant that listens to spoken Arabic, answers in a Saudi dialect, and speaks its reply aloud.

![Chatbot demo](chatbot-demo.jpg)

## How it works

| Step | Technology |
|---|---|
| Speech to text | [RealtimeSTT](https://github.com/KoljaB/RealtimeSTT) (Whisper, Arabic) |
| Reply generation | Cohere `command-r7b-arabic` |
| Text to speech | ElevenLabs `eleven_turbo_v2_5` |
| Server | Flask + Flask-SocketIO (streams microphone audio from the browser) |

## API

| Endpoint | Description |
|---|---|
| `GET /test` | Health check |
| `POST /chat` | Body `{"message": "..."}` returns `{"text": ..., "audio": <base64 audio>}` |
| Socket event `audio_chunk` | Streams microphone audio for live transcription |

## Getting started

Requirements: Python 3.10+, a Cohere API key and an ElevenLabs API key.

```bash
git clone https://github.com/Deemmuhannah/ChatBot.git
cd ChatBot
python -m venv .venv
pip install -r requirements.txt
cp .env.example .env    # then put your own keys in .env
python Chatbot.py
```

The server runs at http://localhost:5000.

## Security

API keys are read from the environment variables `COHERE_API_KEY` and `ELEVENLABS_API_KEY`. Keep them in a local `.env` file, which `.gitignore` keeps out of the repository.
