# WhatsApp Chat & Sentiment Analyzer

A Streamlit-based web application that analyzes exported WhatsApp chat data and provides meaningful insights through statistics, visualizations, word analysis, emoji usage, and sentiment analysis.

The application supports both **group chats** and **individual chats**, allowing users to analyze overall conversations or filter the analysis by a specific participant.

---

## Features

- Upload exported WhatsApp chat (.txt)
- Analyze entire chat or individual users
- View overall chat statistics
- Monthly and daily messaging timeline
- Activity analysis by weekday and month
- Identify the most active participants in a group
- Generate word cloud after removing common stop words
- Display the most frequently used words
- Emoji usage analysis with frequency distribution
- Detect links shared in conversations
- Sentiment analysis of each message
- Hinglish to English translation before sentiment classification

---

## Tech Stack

- Python
- Streamlit
- Pandas
- Matplotlib
- WordCloud
- VADER Sentiment Analyzer
- Deep Translator (Google Translate)
- URLExtract
- Emoji

---

## Project Structure

```
whatsapp-chat-analyzer/
│
├── app.py                 # Streamlit application
├── helper.py              # Analysis and visualization functions
├── preprocessor.py        # Chat preprocessing and parsing
├── stop_hinglish.txt      # Stop words used for word analysis
├── requirements.txt
└── README.md
```

---

## How It Works

1. Export a WhatsApp chat without media.
2. Upload the exported `.txt` file using the Streamlit interface.
3. The application parses the chat into a structured DataFrame.
4. Users can choose to analyze:
   - Entire conversation
   - Individual participant
5. Various statistics and visualizations are generated in real time.

---

## Analysis Provided

### Chat Statistics

- Total messages
- Total words
- Media messages
- Links shared

### Timeline Analysis

- Monthly message timeline
- Daily message timeline

### Activity Analysis

- Most active weekday
- Most active month
- Most active users (group chats)

### Text Analysis

- Word Cloud
- Top 20 most frequently used words

### Emoji Analysis

- Emoji frequency table
- Emoji distribution pie chart

### Sentiment Analysis

Each message is:

1. Translated from Hinglish (or any detected language) to English using Google Translate.
2. Processed using the VADER Sentiment Analyzer.
3. Classified as:
   - Positive
   - Neutral
   - Negative

---

## Installation

Clone the repository

```bash
git clone https://github.com/prime-saurabh65/Whatsapp-Chat-And-Sentiment-Analyzer
```

Move into the project directory

```bash
cd whatsapp-chat-analyzer
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---

## Exporting WhatsApp Chat

1. Open WhatsApp.
2. Open the conversation.
3. Click **Export Chat**.
4. Choose **Without Media**.
5. Save the exported `.txt` file.
6. Upload it into the application.

---

## Sample Workflow

```
Export WhatsApp Chat
        │
        ▼
Upload TXT File
        │
        ▼
Preprocessing
        │
        ▼
DataFrame Creation
        │
        ▼
Statistics + Visualizations
        │
        ▼
Sentiment Analysis
```

---

## Future Improvements

- Conversation summarization using Large Language Models (LLMs)
- Interactive charts using Plotly
- Chat participant network visualization
- Topic modeling
- Toxicity detection
- PDF report generation
- Support for multilingual chats without translation
- Download analysis as CSV or PDF

---

## Limitations

- Designed for WhatsApp exported chat format.
- Translation depends on the Google Translate service.
- Sentiment analysis is rule-based (VADER) and may not fully capture sarcasm or contextual meaning.
- Media files themselves are not analyzed.

---

## Acknowledgements

- Streamlit
- VADER Sentiment
- Google Translator (deep-translator)
- WordCloud
- Pandas