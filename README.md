<div align="center">

# Wiki Telegram Bot

*A Telegram bot that returns Wikipedia excerpts in English or Russian, plus a random cat or meme.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![pyTelegramBotAPI](https://img.shields.io/badge/pyTelegramBotAPI-26A5E4?style=for-the-badge&logo=telegram&logoColor=white) ![wikipedia-api](https://img.shields.io/badge/wikipedia--api-000000?style=for-the-badge&logo=wikipedia&logoColor=white) ![License: not specified](https://img.shields.io/badge/License-not%20specified-lightgrey?style=for-the-badge) ![Last commit](https://img.shields.io/github/last-commit/zhumzhumay/wiki-telegram-bot?style=for-the-badge)

</div>

Student project. The bot describes itself as a learning project that may still be revised. The earlier public bot, [Funny_wikibot](https://t.me/Funny_wikibot), is deactivated.

## 📖 About

Wiki Telegram Bot answers a text message with a short excerpt from a Wikipedia article. The reader picks English or Russian, and the bot replies with the page summary and a button that opens the full article. It can also send a random photo from the local `cats/` and `memes/` folders, show the current chat id, and accept a short review. To use it, run a copy with your own Telegram bot token.

## ✨ Features

- `/start` offers an inline choice between English and Russian. The choice is stored in one process-wide language setting (default `ru`).
- A plain text message is treated as a Wikipedia page title in the selected language.
- When the page exists, the bot sends its summary and an inline button, “Ссылка на полную статью”, pointing at the full URL. Otherwise it replies `Такой статьи не существует`.
- `/help` lists the main commands and shows a reply keyboard for `/help`, `/info`, and `/start`.
- `/info` sends a short description of the bot and credits the author.
- `/extra` opens a reply keyboard for `/id`, `/memes`, and `/котики`.
- `/id` replies with the current chat id.
- `/memes` sends one of four images at random from `memes/` (`meme1.png`–`meme4.png`).
- `/котики` sends one of six photos at random from `cats/` (`cat1.jpg`–`cat6.jpg`).
- `/review` asks for the next message, replies `Спасибо!`, and forwards that text to a fixed Telegram chat.

## 🛠 Tech Stack

| Piece | Role |
| --- | --- |
| Python | Bot implementation in `wikibot.py` |
| pyTelegramBotAPI (`telebot`) | Telegram long polling, messages, keyboards, and photos |
| wikipedia-api | Wikipedia page lookup, summary, and full article URL |
| Python standard library (`random`, `logging`) | Image choice and log lines |

## 📁 Project Structure

```text
wiki-telegram-bot/
├── wikibot.py           # Bot: commands, Wikipedia lookup, polling
├── requirements.txt     # Declared Python dependencies
├── cats/                # Photos served by /котики (cat1.jpg–cat6.jpg)
├── memes/               # Images served by /memes (meme1.png–meme4.png)
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3 and `pip`
- A Telegram bot token

The token in `wikibot.py` is an empty string. Put your token there before starting the bot, and keep the real value out of git.

### Installation

```bash
git clone https://github.com/zhumzhumay/wiki-telegram-bot.git
cd wiki-telegram-bot
python -m venv venv
```

On macOS and Linux:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

`requirements.txt` names `pytelegrambotapi`, `wikipedia-api`, and `random`. `random` is already in the Python standard library and has no matching package on PyPI, so installing that file with pip stops on the `random` line. Install the two third-party packages directly:

```bash
pip install pytelegrambotapi wikipedia-api
```

In `wikibot.py`, set the token the process reads at startup:

```python
token = "YOUR_TELEGRAM_BOT_TOKEN"
```

Start the bot from the repository root. The cat and meme commands open `cats/` and `memes/` with paths relative to the working directory.

## 💡 Usage

```bash
python wikibot.py
```

The script logs `ЗАПУСК БОТА` and then calls `infinity_polling()`, so the process stays running until you stop it. Open the bot in Telegram and try:

1. Send `/start` and tap **English** or **Русский**.
2. Send a page title in that language, such as `Python` after choosing English, or `Париж` after choosing Russian.
3. Read the summary. Use **Ссылка на полную статью** to open the page on Wikipedia.
4. Send `/extra`, then `/memes` or `/котики`, for a random local image.
5. Send `/id` to see this chat’s id, or `/review` and then a follow-up message to leave feedback.

`/help` repeats `/info`, `/help`, `/start`, and `/extra`. `/info` sends the bot’s own description. The language buttons change a single global setting, so every chat handled by that process shares the language chosen most recently.

## 🤝 Contributing

Issues are welcome. To propose a change:

1. Fork the repository.
2. Create a branch for your change.
3. Commit with a clear message.
4. Open a pull request.

## 📄 License

No license has been chosen yet, so all rights are reserved by default. A `LICENSE` file may be added later.

## 👤 Author

**Aiman Zhumabayeva** — [github.com/zhumzhumay](https://github.com/zhumzhumay)

The bot’s `/info` reply also credits Telegram `@zhumzhumay`.
