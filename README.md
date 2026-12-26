# GPT AI Chatbot

> A Gradio chatbot that keeps the conversation history and replies using the OpenAI API.

Your messages are sent to `gpt-3.5-turbo` together with the earlier conversation, so replies stay in context.

## Files

- `main.py` - the whole application
- `Screenshot 2024-03-01 010605.png`, `Screenshot 2024-03-01 010619.png` - app screenshots

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/GPT-AI-.git
cd GPT-AI-
```

1. Install the dependencies. The code uses the older OpenAI interface, so the version matters:
   ```bash
   pip install gradio "openai<1.0"
   ```
2. Set your own OpenAI API key in `main.py`, and do not commit it.
3. Run the app:
   ```bash
   python main.py
   ```

> The app starts with `share=True`, which creates a public link. Change it to `share=False` to keep the chatbot on your computer. All visitors share one conversation history.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
