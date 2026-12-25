# CogniBank: Explainable Banking Chatbot

A banking assistant that runs in the browser and shows its reasoning. For each question it displays the similar past questions it found, how they voted and how confident it is. This is a demo and holds no real account data.

![CogniBank answering a stolen card question](images/screenshot.png)

## How it works

1. **Clean the text:** lowercase, remove punctuation and common words, and reduce words to their stems.
2. **Find similar cases:** compare the question with 40 labelled examples using bag-of-words vectors and cosine similarity.
3. **Vote:** the three nearest examples vote on one of eight topics, such as transfers, loans or fraud.
4. **Answer or ask again:** below 50% confidence, it asks the user to rephrase.
5. **Learn:** the user can confirm or correct the topic, and the new example is used straight away.

Fraud and lost-card questions, and anything it is unsure about, are marked for human review.

## How well it works

With each of the 40 examples hidden in turn, it picks the right topic for 21 of them (53%, against about 13% for a random guess). The main limits are the small example set and the simple word matching, so more examples or sentence embeddings are the natural next step.

## Run it

Download `index.html` and open it in a browser with an internet connection. No installation is needed.

For AI-written replies, paste your own Google Gemini API key at the top of the page. The key is saved in your browser and your messages are sent to Google. Without a key, it uses built-in replies.

## Built with

HTML, JavaScript, Tailwind CSS, Google Gemini API (optional)

## About this project

Individual university project for a Cognitive Computing module.
