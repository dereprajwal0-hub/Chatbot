# Technical Documentation: Feedback Bot V1

## System Architecture
The application runs as a synchronous script. It follows a linear `Input -> Process -> Storage` architecture.

### 1. Data Flow
1.  **User Input:** Captured via standard input (`stdin`).
2.  **Validation Layer:** Loops until valid data types (Integer 1-5) are received.
3.  **Processing Layer:** 
    *   Text is converted to lowercase.
    *   Strings are compared against predefined sentiment arrays.
4.  **Storage Layer:** Data is appended to `feedback_data.csv` using Python's `csv` library.

### 2. "ScaleDown" Implementation
In this beginner version, the **ScaleDown** philosophy is applied by avoiding heavy Machine Learning libraries (like TensorFlow or PyTorch). 
*   **Logic Compression:** Sentiment analysis is achieved via O(n) keyword lookup rather than neural network processing.
*   **Performance:** Processing time is <0.01s per response.
*   **Size:** The entire bot logic is contained in less than 80 lines of code.

## Functional Modules

### `analyze_sentiment(text)`
*   **Input:** String (User comment).
*   **Logic:** 
    *   The function contains two lists: `positive_words` and `negative_words`.
    *   It checks if any word in the user's input exists within these lists.
    *   **Priority:** Checks for positive matches first, then negative. If neither is found, defaults to "Neutral".
*   **Return:** String ("Positive", "Negative", "Neutral").

### `save_feedback(...)`
*   **Function:** Handles file I/O operations.
*   **Error Handling:** It uses a `try/except` block to detect if the CSV file already exists.
    *   *If file missing:* Creates file and writes Headers.
    *   *If file exists:* Appends data directly.
*   **Schema:** 
    *   `Timestamp`: Date and time of entry.
    *   `Customer Name`: String.
    *   `Rating`: Integer.
    *   `Comment`: String.
    *   `Detected Sentiment`: String.

### `feedback_bot()` (Main Loop)
This function orchestrates the user experience.
*   **Latency Simulation:** Uses `time.sleep(1)` to make the bot feel more "human" and less robotic.
*   **Dynamic Branching:** 
    *   *Scenario A:* Low Rating (<3) or Negative Sentiment -> Triggers "Manager Flag" response.
    *   *Scenario B:* High Rating (5) or Positive Sentiment -> Triggers "Gratitude" response.
    *   *Scenario C:* Average/Neutral -> Triggers standard "Thank You".

## Limitations & Future Roadmap
This V1 "Beginner" version has specific limitations designed for simplicity:
1.  **Sentiment Nuance:** It cannot detect sarcasm or context (e.g., "Not bad" might trigger "Negative" due to the word "bad").
2.  **Concurrency:** Can only handle one user at a time locally.
3.  **Storage:** CSV files are not suitable for massive scale (1M+ rows).

**Upgrade Path (V2):**
*   Replace CSV with SQLite or PostgreSQL.
*   Replace Keyword matching with NLTK or OpenAI API.
*   Deploy to a web server (Flask/Django) for web-based access.