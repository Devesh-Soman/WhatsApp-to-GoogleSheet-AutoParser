# WhatsApp-to-GoogleSheet-AutoParser

## Project Overview
**WhatsApp-to-GoogleSheet-AutoParser** is a Python + Flask project that listens for WhatsApp messages via Twilio, extracts basic information (Name, Phone, Summary, Message Type) from text or documents (PDF/DOCX), and saves it to a Google Sheet in real-time.

### Features
- Receives WhatsApp messages and files in real-time.
- Extracts Name, Phone, Summary, and Type of Message.
- Supports PDFs and DOCX files.
- Stores all extracted data in a Google Sheet.
- Logs actions in real-time using Flask in Colab or local environment.

---

## Project Structure
WhatsApp-to-GoogleSheet-AutoParser/
│
├─ service.json # Google Service Account credentials (keep private)
├─ app.py # Main Flask app
├─ requirements.txt # Python dependencies
├─ README.md # Project instructions
└─ .gitignore # Ignore environment files

---

## Requirements
- Python 3.10+
- Twilio account with WhatsApp sandbox
- Google Cloud Service Account with Sheets & Drive API enabled
- Ngrok account for webhook exposure

---


