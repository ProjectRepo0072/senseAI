# SenseAI - AI Health Assistant

SenseAI is a simple web application that helps users understand possible health conditions based on their symptoms and pictures.

It uses Google Gemini API to analyze user input and provide preliminary health insights for awareness purposes only. It is NOT a replacement for professional medical diagnosis.

Live Demo: [Add your link here]
GitHub: https://github.com/Devara997/senseAI

## Features
- Symptom-based analysis - Enter symptoms like fever, cough, headache
- Image-based input - Upload picture of visible issue like skin rash
- AI-powered insights - Get possible conditions, precautions, and next steps
- Patient-friendly UI - Simple and easy to use for anyone
- Safety disclaimer - Clearly states this is not medical advice

## Tech Stack
- Frontend: HTML, CSS, JavaScript
- AI: Google Gemini API (via API wrapper)
- Hosting: GitHub Pages / Netlify

## How It Works
1. User enters symptoms or uploads an image
2. Frontend sends the input to Gemini API with a structured prompt
3. Gemini returns possible conditions and general guidance
4. Results are displayed in a clean, readable format

## How To Run Locally
1. Clone the repo
   git clone https://github.com/Devara997/senseAI.git
2. Open the project folder
3. Add your Gemini API key in `config.js` / `.env`
   GEMINI_API_KEY = your_api_key_here
4. Open `index.html` in your browser

## Disclaimer
SenseAI provides AI-generated information for educational and awareness purposes only. Always consult a qualified doctor for diagnosis and treatment. Do not rely solely on this tool for medical decisions.

## Future Improvements
- User login and symptom history
- Doctor appointment booking
- Multilingual support (Telugu, Hindi, English)
- Chat-based follow-up questions

## Author
Koushik - B.Tech Graduate | Aspiring Java Full Stack Developer
