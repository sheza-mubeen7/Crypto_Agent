# 🚀 Crypto Agent

This project is an AI-powered chatbot built using Chainlit and the Google Gemini API. It provides real-time cryptocurrency price tracking by fetching data from the CoinGecko API.

## 🛠️ Requirements

To run this project, ensure you have the following:

* **Python 3.9+**
* **A valid `GEMINI_API_KEY`**

## 📂 Project Structure

* **`agent_crypto.py`**: The main entry point. It configures the Gemini model, manages the chat history, and initializes the Chainlit interface.
* **`tools.py`**: Contains the logic for the `get_crypto_price` tool, which interacts with the CoinGecko API to fetch real-time market data.
* **`chainlit.md`**: Customizes the welcome screen displayed to users when they start the chat.

## 💡 Usage

Once the application is running, open the provided local URL (typically `http://localhost:8000`) in your browser. You can ask the bot for cryptocurrency prices, such as:

* "What is the price of bitcoin?"
* "Get price of ethereum in usd"
