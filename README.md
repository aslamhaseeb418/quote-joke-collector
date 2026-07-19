# Quote & Joke Collector 🎭

A simple Python CLI app that fetches random jokes and quotes from public APIs, and lets you save your favorites to a local file.

## Features

- 😂 Get a random joke ([Official Joke API](https://official-joke-api.appspot.com/))
- 💬 Get a random quote ([ZenQuotes API](https://zenquotes.io/))
- ⭐ Save your favorite joke/quote with a timestamp
- 📖 View all saved favorites

## Demo

```
[1] Random Joke
[2] Random Quote
[3] Save in favorites
[4] See all favorites
[5] Exit

Enter your choise: 1
200
{'type': 'general', 'setup': "Why don't scientists trust atoms?", 'punchline': 'Because they make up everything!', 'id': 123}
```

## Requirements

- Python 3.7+
- `requests` library

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/quote-joke-collector.git
   cd quote-joke-collector
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the app:
   ```bash
   python app.py
   ```

## How It Works

The app uses object-oriented programming — a `Quote_and_Jok_Collector_App` class handles fetching, saving, and displaying jokes/quotes. Favorites are stored locally in `file.txt` with the type, content, and date/time.

## Project Structure

```
quote-joke-collector/
│
├── app.py              # Main application file
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
└── file.txt             # Auto-generated file storing favorites
```

## Future Improvements

- [ ] Add option to delete a favorite
- [ ] Store favorites in JSON instead of plain text
- [ ] Add a simple GUI using Tkinter or Flask web version
- [ ] Handle "no internet" case more gracefully with retries

## Author

**Haseeb Khan**

## License

This project is open source and available under the [MIT License](LICENSE).
