# 🎥 Video Summarizer using Whisper & Gemini AI

> An AI-powered application that transcribes audio/video files and generates intelligent summaries, key insights, keywords, action items, quiz questions, and more using OpenAI Whisper and Google Gemini.

---

## 📌 Project Overview

This project is an end-to-end AI pipeline that converts spoken content from an uploaded audio or video file into meaningful textual insights.

The application uses:

- **OpenAI Whisper** for Speech-to-Text conversion
- **Google Gemini** for intelligent text summarization and analysis
- **Google Colab** as the development environment

Unlike traditional summarizers, this project not only creates a summary but also extracts important information such as key takeaways, action items, keywords, quiz questions, and a markdown mind map.

---

# 🚀 Features

✅ Upload Audio/Video Files

✅ Automatic Speech-to-Text Transcription

✅ Automatic Language Detection

✅ Transcript Generation

✅ Transcript Cleaning

✅ Smart Text Chunking

✅ AI-Based Summary Generation

✅ Bullet Point Summary

✅ Key Takeaways

✅ Important Keywords Extraction

✅ Action Items Detection

✅ Quiz/Interview Question Generation

✅ Markdown Mind Map Generation

✅ Export Results to

- TXT
- PDF
- DOCX

✅ Download Complete Project Results

---

# 🏗️ Project Workflow

```text
                 Audio / Video File
                         │
                         ▼
               OpenAI Whisper Model
                         │
                         ▼
                  Raw Transcript
                         │
                         ▼
                 Transcript Cleaning
                         │
                         ▼
                  Smart Chunking
                         │
                         ▼
                Google Gemini AI
                         │
     ┌──────────┬────────┼────────┬─────────┐
     ▼          ▼        ▼        ▼         ▼
 Summary   Keywords  Quiz     Mind Map  Action Items
```

---

# 📂 Project Structure

```
YouTube-Summarizer/

│
├── transcript.txt
├── summary.txt
├── bullet_summary.txt
├── keywords.txt
├── key_takeaways.txt
├── action_items.txt
├── quiz_questions.txt
├── mind_map.md
│
├── output/
│     ├── summary.pdf
│     ├── summary.docx
│     ├── project_report.txt
│
└── youtube_summary_results.zip
```

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| Google Colab | Development Environment |
| OpenAI Whisper | Speech Recognition |
| Google Gemini API | AI Summarization |
| PyTorch | Deep Learning Backend |
| FFmpeg | Audio Processing |
| python-docx | DOCX Export |
| reportlab | PDF Generation |

---

# 📦 Required Libraries

```python
openai-whisper
torch
google-genai
python-docx
reportlab
ffmpeg
tqdm
```

---

# ⚙️ Installation

Install all required libraries.

```python
!pip install openai-whisper
!pip install google-genai
!pip install python-docx
!pip install reportlab
!apt install ffmpeg
```

---

# ▶️ How to Run

### Step 1

Open the notebook in Google Colab.

---

### Step 2

Install dependencies.

---

### Step 3

Upload an audio or video file.

Supported formats:

- MP3
- WAV
- MP4
- M4A
- MKV

---

### Step 4

Load the Whisper model.

---

### Step 5

Generate transcript.

---

### Step 6

Generate AI summary using Gemini.

---

### Step 7

Download generated reports.

---

# 📊 Generated Outputs

The application produces multiple AI-generated outputs.

| Output | Description |
|---------|-------------|
| Transcript | Complete speech transcription |
| Summary | Concise summary |
| Bullet Summary | Summary in bullet format |
| Key Takeaways | Important insights |
| Keywords | Important words/topics |
| Action Items | Suggested actions |
| Quiz Questions | Automatically generated questions |
| Mind Map | Markdown hierarchical representation |
| PDF | Exportable report |
| DOCX | Word report |

---

# 📈 Performance

| Task | Model Used |
|-------|------------|
| Speech Recognition | Whisper Base |
| Summarization | Gemini 2.5 Flash |

For a 10-second audio clip:

- Transcription: ~10–20 seconds (CPU)
- AI Summary: ~2–5 seconds

> Actual time depends on hardware and file length.

---

# 💡 Future Improvements

- Streamlit / Gradio Web Application
- YouTube URL Support
- Multi-language Summarization
- Speaker Diarization
- Real-time Transcription
- Chat with Transcript (RAG)
- Sentiment Analysis
- Topic Modeling
- Named Entity Recognition (NER)
- Automatic Timestamp Generation

---

# 📚 Learning Outcomes

This project demonstrates practical implementation of:

- Speech Recognition
- Natural Language Processing (NLP)
- Prompt Engineering
- Large Language Models (LLMs)
- Google Gemini API
- Whisper AI
- AI-based Document Generation
- File Processing
- Python Automation

---

# 📸 Sample Outputs

- Transcript
- AI Summary
- Bullet Summary
- Keywords
- Mind Map
- PDF Report
- DOCX Report


# 👨‍💻 Author

**Dipanshu**

Engineering Student | AI & Machine Learning Enthusiast
