# 📝 Text Summarizer

A lightweight **AI-powered Text Summarization Application** built using **Hugging Face Transformers, T5, FastAPI, and PyTorch**.

The application takes lengthy text or dialogue as input and generates a concise, meaningful summary using a locally stored T5 model. It provides a simple web interface along with a REST API for summarization.

## 🚀 Features

- **AI-Powered Summarization:** Generates concise summaries using the T5 (Text-to-Text Transfer Transformer) architecture.
- **Simple Web Interface:** Paste your text and generate summaries through an easy-to-use interface.
- **FastAPI Backend:** Provides a REST API for text summarization.
- **Local Model Inference:** Loads the T5 model from local storage.
- **Automatic Device Detection:** Supports Apple MPS, NVIDIA CUDA, and CPU execution.
- **Text Preprocessing:** Cleans input text by removing HTML-like tags and normalizing whitespace.
- **Optimized Generation:** Uses beam search to generate summaries.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyTorch | Deep learning framework |
| Hugging Face Transformers | T5 model implementation |
| T5 | Text summarization model |
| FastAPI | Backend API |
| HTML, CSS, JavaScript | Frontend |
| Jinja2 | HTML templating |

## 📂 Project Structure

```text
text-summarizer/
│
├── save_summary_model/   # Saved T5 model and tokenizer
│
├── app.py                # FastAPI backend and summarization logic
│
├── index.html            # Frontend interface
│
├── requirements.txt      # Python dependencies
│
└── README.md             # Project documentation
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Master-dread/text-summarizer.git
```

### 2. Navigate to the Project Directory

```bash
cd text-summarizer
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Verify Model Directory

Make sure the `save_summary_model/` directory contains the required Hugging Face T5 model and tokenizer files.

The application loads the model from this directory during startup.

### 6. Run the Application

```bash
uvicorn app:app --reload
```

### 7. Access the Application

Open your browser and navigate to:

```text
http://127.0.0.1:8000
```

The application is now ready to summarize text!

## 💻 API Usage

The application exposes a REST API through FastAPI.

### Endpoint

```http
POST /summarize/
```

### Request Body

```json
{
  "dialogue": "Artificial Intelligence is transforming the modern world..."
}
```

### Example Response

```json
{
  "summary": "Artificial Intelligence is transforming various industries and changing how people work and interact with technology."
}
```

You can also explore the interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

## 🧠 How It Works

The application follows a straightforward NLP pipeline:

1. **Input:** The user enters or pastes text through the web interface.
2. **Preprocessing:** Input text is cleaned and normalized.
3. **Tokenization:** The Hugging Face tokenizer converts the text into model-compatible tokens.
4. **Inference:** The T5 model processes the input and generates a summary using beam search.
5. **Output:** The generated summary is returned through the API and displayed on the web interface.

### Model Configuration

| Parameter | Configuration |
|---|---|
| Model Architecture | T5 |
| Maximum Input Length | 512 tokens |
| Maximum Summary Length | 150 tokens |
| Beam Search | 4 beams |
| Inference | PyTorch |
| Device | MPS / CUDA / CPU |

**Note:** Inputs exceeding the configured token limit are truncated before inference.

## 🔮 Future Improvements

- Support for PDF and DOCX document summarization.
- Adjustable summary length.
- Multiple summarization modes.
- Improved frontend experience.
- Batch text summarization.
- Deployment as a cloud-hosted application.

## 👨‍💻 Author

**Dhruv Chandra Priyadarshi**

GitHub: [@Master-dread](https://github.com/Master-dread)

---

⭐ If you find this project useful, consider giving the repository a star!
