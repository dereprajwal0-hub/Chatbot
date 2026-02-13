# Chatbot
# Feedback Collection Bot (Basic CLI Version)

## Description
This is a lightweight, command-line interface (CLI) chatbot designed to gather customer insights. It serves as a Minimum Viable Product (MVP) for a larger survey ecosystem.

The bot engages the user in a short conversation to collect:
1.  **Identity:** Customer Name.
2.  **CSAT Score:** A satisfaction rating from 1 to 5.
3.  **Qualitative Feedback:** Open-ended comments.

It utilizes basic **ScaleDown** principles (efficient code logic without heavy AI dependencies) to perform instant sentiment analysis and saves all data locally to a CSV file.

## Features
*   **Conversational Interface:** Runs directly in the terminal.
*   **Input Validation:** Ensures CSAT ratings are strictly integers between 1-5.
*   **Instant Sentiment Analysis:** Uses keyword matching to detect Positive, Negative, or Neutral sentiment immediately.
*   **Dynamic Responses:** The bot reacts differently based on the score and sentiment detected.
*   **Auto-Logging:** Automatically creates and appends data to a CSV file.

## Prerequisites
*   **Python 3.x** installed on your machine.
*   No external libraries are required (uses standard `csv`, `time`, and `datetime` libraries).

## Installation
1.  Download or create the file `bot.py` containing the source code.
2.  Ensure you have permission to write files in the directory (so the CSV can be created).

## Usage
1.  Open your terminal or command prompt.
2.  Navigate to the folder containing the script.
3.  Run the bot:
    ```bash
    python bot.py
    ```
4.  Follow the on-screen prompts.

## Output
After a survey is completed, a file named `feedback_data.csv` will be generated in the same folder. You can open this file in Excel, Google Sheets, or any text editor.

**Sample Data:**
| Timestamp | Customer Name | Rating (1-5) | Comment | Detected Sentiment |
| :--- | :--- | :--- | :--- | :--- |
| 2023-10-27 10:00:01 | John Doe | 5 | Great service! | Positive |