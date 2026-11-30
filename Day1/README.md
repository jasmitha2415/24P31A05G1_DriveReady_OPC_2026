# Groq AI Applications using Python

## 📌 Project Overview

This project demonstrates how to integrate **Groq AI models** into Python applications using the Groq API.

It contains two simple Generative AI applications developed using Python and Google Colab:

1. **AI Joke Generator** – Generates humorous jokes using an AI language model.
2. **Sweet Crumbs Home Bakery Assistant** – An AI-powered customer support assistant that answers bakery-related queries based on predefined business information and instructions.

## 🚀 Technologies Used

- Python
- Google Colab
- Groq API
- Groq Python SDK
- GPT-OSS-20B Model
- Generative AI
- Prompt Engineering

## 📂 Project Structure

```text
Groq-AI-Applications/
│
├── Groq_AI_Applications.ipynb
└── README.md
```

## 1. AI Joke Generator

### Description
A simple AI application that generates jokes based on user prompts.

### Features
- Uses Groq API for AI-generated responses.
- Uses system prompts to define the AI's personality.
- Generates humorous responses based on user instructions.

### Example Prompt

```python
messages=[
    {"role": "system", "content": "You are a funny joker"},
    {"role": "user", "content": "Tell me a joke"}
]
```

## 2. Sweet Crumbs Home Bakery Assistant

### Description
An AI-powered virtual assistant designed to handle customer queries for a home bakery.

### Business Information

| Product | Price |
|---|---:|
| Plum Cake | Rs 500 |
| Chocolate Cake | Rs 650 |
| Cupcake | Rs 80 |

### Features

- Provides bakery product prices.
- Informs customers about eggless cake availability.
- Communicates the 24-hour advance-order requirement.
- Follows predefined business rules.
- Responds in English or Telugu according to the customer's language.
- Avoids making unverified delivery-time promises.

### Example Customer Query

"Can I get an eggless cake today evening?"

### Expected Behaviour

The assistant informs the customer about the 24-hour advance-order policy and eggless cake availability.

## ⚙️ Installation and Setup

### Step 1: Install the Groq SDK

```python
!pip install -q groq
```

### Step 2: Configure the API Key

1. Create an API key from [Groq Console](https://console.groq.com/keys).
2. Open Google Colab.
3. Navigate to Secrets (🔑).
4. Add a secret named `GroqAi`.
5. Paste your API key as its value.
6. Enable Notebook access.

### Step 3: Initialize the Groq Client

```python
from google.colab import userdata
from groq import Groq

client = Groq(
    api_key=userdata.get("GroqAi")
)
```

### Step 4: Run the Notebook

Run the notebook cells sequentially in Google Colab.

## 🧠 Concepts Learned

- API integration
- API authentication
- Large Language Models (LLMs)
- System prompts and user prompts
- Prompt engineering
- Temperature parameter
- AI response generation
- Token usage monitoring
- Building rule-based AI assistants

## 🎯 Learning Outcomes

Through this project, I explored how to connect Python applications with an LLM using Groq API and how to control AI responses through system instructions and prompt engineering.

## 🔮 Future Improvements

- Add dynamic customer input.
- Maintain conversation history.
- Integrate a product menu.
- Add order collection functionality.
- Develop a