# Next Word Predictor

A deep learning web application that predicts the next word in a sentence using a trained **LSTM (Long Short-Term Memory)** model. Built with NLP preprocessing and deployed using Streamlit.

## Live Demo

🔗 https://next-word-predictor2.streamlit.app/

## Features

* Predicts the next likely word based on user input
* Built using LSTM neural network
* Interactive UI with Streamlit
* NLP preprocessing with tokenization and padding
* Fast and lightweight deployment

## Tech Stack

* Python
* TensorFlow / Keras
* LSTM
* NLP
* Streamlit
* NumPy
* Pickle

## Installation & Setup

1. Clone the repository

```bash id="1kh2u4"
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

2. Install dependencies

```bash id="djlwmv"
pip install -r requirements.txt
```

3. Run the application

```bash id="lq8ml5"
streamlit run app.py
```

## How It Works

* Text data is cleaned and tokenized.
* Input sentence is converted into padded sequences.
* LSTM model learns contextual word patterns.
* The model predicts the most probable next word.

## Future Improvements

* Top 3 word predictions
* Better UI/UX
* Larger training dataset
* Transformer-based version

## Author

Naman Bagoria
