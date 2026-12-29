# Spam Shield

A web app that checks whether a message or screenshot is likely to be spam.

**Live demo:** https://spam-detection-nppuwpaxsvbtft8ydf3efy.streamlit.app/

## Features

- Accepts pasted text or a screenshot
- Returns a spam score from 0 to 100
- Explains the result and suggests what to do

## How it works

The app sends your message to Google's Gemini model through its API and displays the response. Gemini is a pretrained model, so no training was done for this project.

## Built with

- Python
- Streamlit
- Google Gemini API

## Run locally

1. Install the requirements: `pip install -r requirements.txt`
2. Create `.streamlit/secrets.toml` containing `GEMINI_API_KEY = "your-key"`
3. Start the app: `streamlit run spam.py`

## Limitations

The score is the model's estimate and can be wrong. Do not paste sensitive personal information.

## Author

Your Name
