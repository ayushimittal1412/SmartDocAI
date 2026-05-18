# SmartDocAI

A Streamlit-based document AI app for OCR, speech, and text analysis.

## Setup

1. Open PowerShell and go to the project directory:

```powershell
cd C:\Users\ayush\Downloads\SmartDocAI-main\SmartDocAI-main
```

2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

> For a cleaner environment, use a virtual environment:
>
> ```powershell
> python -m venv .venv
> .\.venv\Scripts\Activate.ps1
> python -m pip install -r requirements.txt
> ```

## Run

Start the Streamlit app from the project directory:

```powershell
cd C:\Users\ayush\Downloads\SmartDocAI-main\SmartDocAI-main
streamlit run app.py
```

If you are in the parent folder instead, run:

```powershell
streamlit run .\SmartDocAI-main\app.py
```

Then open the local URL shown in the terminal.

## Notes

- The main app entrypoint is `app.py`.
- If you add new Python packages, update `requirements.txt` accordingly.
- This project currently depends on libraries such as `streamlit`, `easyocr`, `torch`, `openai-whisper`, `gTTS`, and `librosa`.
