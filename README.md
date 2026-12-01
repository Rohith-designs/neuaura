
# NEUAURA — Breaking Language Barriers Through Voice

**A multilingual voice-powered restaurant communication and order management platform.**

NEUAURA helps restaurant customers and staff communicate naturally even when they speak different languages. Customers can speak in their preferred language while waiters receive translated messages in theirs, making restaurant interactions easier and more accessible.

## The Problem

Language barriers in restaurants can lead to:
- Misunderstood food orders and customizations.
- Communication difficulties between customers and waiters.
- Incorrect orders and poor customer experiences.
- Challenges in collecting meaningful customer feedback.

## Our Solution

NEUAURA provides a voice-first multilingual assistant that enables customers and restaurant staff to communicate through speech, translates conversations, assists with food order extraction, and supports restaurant operations.

## Key Features

- **Two-way voice translation:** Customers and waiters can communicate in different languages.
- **Speech recognition:** Converts spoken conversations into text.
- **Translated audio playback:** Plays translated messages so both participants can hear them.
- **Voice-based order extraction:** Identifies food items, quantities, and customizations from customer speech.
- **Order confirmation:** Allows waiters to review and confirm extracted orders.
- **Kitchen dashboard:** Tracks orders through their preparation lifecycle.
- **Waiter management:** Provides table and order management features.
- **Voice-based customer feedback:** Collects multilingual feedback with original transcripts and translated text.
- **Feedback analytics:** Helps managers understand ratings, complaints, and customer experience.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Speech-to-Text | Sarvam AI Saaras |
| Translation | Sarvam AI Mayura |
| Text-to-Speech | Sarvam AI Bulbul |
| API communication | REST APIs |
| Containerization | Docker, Docker Compose |

## Supported Languages

The current prototype supports:
- English
- Hindi
- Telugu

## Getting Started

### Prerequisites

- Docker Desktop with Docker Compose
- A Sarvam AI API key for voice and translation features

### Run with Docker Compose

1. Clone the repository:

   ```bash
   git clone https://github.com/Rohith-designs/neuaura.git
   cd neuaura
   ```

2. Create your backend environment file:

   ```bash
   copy backend/.env.example backend/.env
   ```

   On macOS/Linux, use:

   ```bash
   cp backend/.env.example backend/.env
   ```

3. Open `backend/.env` and add your Sarvam AI API key:

   ```env
   SARVAM_API_KEY=your_sarvam_api_key_here
   PORT=5000
   ```

4. Start the application:

   ```bash
   docker compose up --build
   ```

5. Open the application:

   - Frontend: http://localhost:5173
   - Backend health check: http://localhost:5000/api/health

To stop the application, press `Ctrl + C` and run:

```bash
docker compose down
```

### Running without an API key

The application can start without a configured Sarvam API key. However, speech recognition, translation, and text-to-speech features require a valid API key.

**Never commit your actual `.env` file or expose your API key publicly.**

## Project Structure

```text
neuaura/
├── backend/
│   ├── server.js
│   ├── Dockerfile
│   └── .env.example
├── src/
│   └── App.jsx
├── Dockerfile
├── compose.yaml
├── package.json
└── README.md
```

## Project Status

NEUAURA is currently a working web application prototype. Core voice communication, translation, order extraction, and restaurant management workflows are being developed and tested.

## Future Scope

- Expand support for more Indian and international languages.
- Improve food item recognition and multilingual menu matching.
- Add persistent database storage and authentication.
- Develop restaurant analytics and reporting.
- Explore dedicated wearable hardware for hands-free restaurant communication.

## Team

Built for the **Scaler × Wispr Flow Build for Bharat Hackathon**.

## License

This project is currently a hackathon prototype. Licensing details will be added later.
