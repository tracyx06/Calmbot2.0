# Calmbot 2.0

Calmbot 2.0 is an AI-powered mental health chatbot that detects user emotions using NLP and provides supportive responses.

## Features
- Emotion detection using Transformer model (DistilBERT)
- Trained on GoEmotions dataset
- Interactive chatbot UI using Streamlit

## Tech Stack
- Python
- PyTorch
- Transformers
- Streamlit

## How to Run

1. Install dependencies:
pip install torch transformers streamlit datasets scikit-learn

2. Train the model:
python train.py

3. Run the chatbot:
streamlit run app.py

## Project Structure
calmbot/
│── train.py
│── app.py
│── calmbot_model/
│── README.md
