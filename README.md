# Granthasaara Telegram Bot 📚

A Telegram bot that lets users explore and ask questions about Indian literary classics using AI-powered retrieval and Google Gemini.

## Supported Books

- **Mankutimmana Kagga** — An ancient Kannada philosophical text
- **Mahabharata** — The epic Indian tale

## Features

- 📖 Select a book and ask questions interactively
- 🤖 AI-powered answers using Google Gemini and LangChain RAG
- 💬 Telegram-style formatted responses with emojis and bold text
- 🔄 Switch between books anytime with `/change_book`

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set environment variables** (create a `.env` file):
   ```env
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token
   GOOGLE_API_KEY=your_google_api_key
   ```

3. **Run the bot:**
   ```bash
   python telegram_bot.py
   ```

## Bot Commands

| Command | Description |
|---------|-------------|
| `/start` | Show welcome message and book selection |
| `/help` | Show help information |
| `/change_book` | Switch to a different book |

## Tech Stack

- Python
- [pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI)
- [LangChain](https://github.com/langchain-ai/langchain)
- [Google Generative AI (Gemini)](https://ai.google.dev/)
- [ChromaDB](https://www.trychroma.com/) for vector storage
