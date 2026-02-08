# Pamphleteer: AI-Powered Course Note Generator

**Pamphleteer** is an automated pipeline that converts raw classroom audio recordings and lecture slides into a comprehensive, professionally formatted PDF textbook. 

It leverages **Whisper** for speech-to-text, **PDF extraction** for context, and **Ollama (LLM)** to synthesize structured chapters, finally compiling them using **Pandoc**.

## 🚀 Features

* **Audio Enhancement:** Auto-levels quiet professor voices and loud student noises using dynamic range compression.
* **Smart Transcription:** Uses `faster-whisper` with hallucination checks to transcribe Persian/English audio.
* **Contextual RAG:** Extracts keywords and text from PDF slides to ground the LLM's generation.
* **AI Authoring:** Generates detailed, academic-style textbook chapters based on a defined curriculum.
* **PDF Publishing:** Merges Markdown files and converts them to PDF using XeLaTeX.

## 🛠️ Setup & Requirements

### Prerequisites
1.  **Python 3.8+**
2.  **FFmpeg** (Required for Pydub/Audio processing)
3.  **Ollama** (Running locally with a model like `qwen` or `llama3`)
4.  **Pandoc** & **MiKTeX/TeXLive/XeLatex** (For PDF generation)

### Installation

```bash
pip install -r requirements.txt

or

pip install faster-whisper pydub scipy natsort pdfplumber deep-translator ollama
```

### 📂 Usage

Place Files:

Put audio recordings (.mp3) in classroom_audios/.

Put lecture slides (.pdf) in slides/.

Configure Curriculum:

Open pamphleteer_generator.ipynb.

Update the CURRICULUM dictionary with your specific chapter titles.

Run the Notebook:

Execute cells sequentially to Transcribe -> Analyze Slides -> Generate Text -> Compile PDF.

## 📝 TODO

[ ] Add support for direct YouTube URL input.

[ ] Improve vector-based retrieval (RAG) instead of keyword matching.

[ ] Add a graphical user interface (GUI).

[ ] Use AirLLM instead of Ollama for run 70B LLM on a single 4GB GPU card.

er the MIT License. See the LICENSE file for details.

## 📧 Contact
If you have any questions or issues, please feel free to contact me at [shahriar.hd@outlook.com](mailto://shahriar.hd@outlook.com).