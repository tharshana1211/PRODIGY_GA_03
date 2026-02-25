📌 **Markov Chain Text Generator (Bigram Model)**

🚀 **Project Overview**

This project implements a Bigram-based Markov Chain Text Generator using Python.

The model generates new text by predicting the next word based on the previous two words using probabilistic transitions.

This project was developed as part of my Generative AI Internship to understand statistical text generation techniques before deep learning models like GPT.

🧠 **What is a Markov Chain?**

A Markov Chain is a statistical model where:

The next state depends only on the current state.

In this project:

The "state" is a pair of two consecutive words (Bigram).

The next word is predicted based on learned transitions from training text.

🔍**How It Works**

1️⃣ Data Preparation

Input text is cleaned and converted into lowercase.

Text is split into words.


2️⃣ Model Building

A dictionary is created where:

(current_word1, current_word2) → [list of possible next words]

Example:

("i", "love") → ["artificial", "machine"]

3️⃣ Text Generation

Start with two words.

Randomly select next word from learned transitions.

Move the window forward.

Repeat for desired length.

📝 **Sample Output**

Generated Text:
i love artificial intelligence and machine learning is powerful

📌 **Future Improvements**

Implement trigram model

Add weighted probability selection

Train using large real-world datasets

Build a simple web interface

Compare results with GPT-based models
