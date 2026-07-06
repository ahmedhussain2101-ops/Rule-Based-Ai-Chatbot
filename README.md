Here is a detailed breakdown of this project, explaining what it does, how it works, and its architectural structure.

---

## Project Overview

This project is a **Rule-Based CLI (Command Line Interface) Chatbot** built in Python. Instead of using advanced machine learning or neural networks, it relies on static conditional logic (`if/elif/else` statements) to simulate a conversation. It operates entirely within the terminal, prompting the user for input and serving immediate, predefined answers based on recognized keywords.

---

## Key Core Concepts

### 1. Text Normalization

Before evaluating what the user typed, the code cleans the input data:

```python
message = user_input.lower().strip()

```

* **`.lower()`**: Converts all text to lowercase so that "HELLO", "Hello", and "hello" are all treated exactly the same.
* **`.strip()`**: Removes any accidental leading or trailing spaces (e.g., " hi " becomes "hi").

### 2. Keyword Matching (The "Brain")

The chatbot uses an `if-elif-else` chain to determine its response:

* **Exact Matches:** For greetings ("hi") or exits ("bye"), it checks if the message is exactly in a specified list using `if message in [...]`.
* **Keyword Extraction:** For queries like weather or jokes, it checks if a specific keyword exists *anywhere* inside the sentence using the `in` operator (e.g., if the user types *"tell me a joke"*, it catches the word *"joke"*).
* **Fallback Response (`else`):** If the user types something the code doesn't recognize, it defaults to a polite error message ("*Sorry, I do not understand that...*").

### 3. Interactive Loop

The application keeps the conversation going using a `while True:` loop. This creates an infinite cycle of:

1. Asking for user input.
2. Generating a response.
3. Printing the response.
4. Checking if the user typed an exit command (`bye`, `exit`, `quit`) to break the loop and end the program.

---

## Code Architecture Breakdown

* **`chatbot_response(user_input)`**: The core logic function. It handles data processing and string matching, returning the appropriate bot response.
* **`main()`**: The application driver. It manages the user interface (the terminal display), handles the infinite loop, and checks for the exit trigger.
* **`if __name__ == "__main__":`**: A standard Python safeguard. It ensures that the `main()` function only runs if this specific script is executed directly, preventing it from running automatically if it's ever imported into another file.

---

## Project Use Case & Limitations

* **What it's great for:** An excellent beginner project for practicing Python fundamentals like functions, loops, string manipulation, and conditional control flow.
* **Limitations:** It lacks contextual awareness. It cannot remember what you said two lines ago, and if a user makes a typo (e.g., "helo"), the chatbot will fail to recognize the intent.
