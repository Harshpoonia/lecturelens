# LectureLens

**Turns a YouTube lecture into notes, quizzes and flashcards, with a tutor that links its answers to the moment in the video.**

[Open the app](https://lecturelen.streamlit.app) | [See a sample study pack (PDF)](assets/samples/study-pack-python-course.pdf)

![The tutor answers a question in Hinglish and links to 01:39 and 02:10 in the video](assets/screenshots/chat.png)

[![CI](https://github.com/Harshpoonia/lecturelens/actions/workflows/ci.yml/badge.svg)](https://github.com/Harshpoonia/lecturelens/actions/workflows/ci.yml)

## What it does

- **Notes and chapters:** a summary, key points and concepts, with chapters that jump the player to that moment.
- **Tutor:** answers from the transcript, with timestamps you can click.
- **Quiz:** 3 to 15 questions with explanations. You can retry only what you missed.
- **Flashcards:** mark what you know, review weak cards, and export to Anki.
- **Export and audio:** PDF, HTML, Markdown, captions and text-to-speech.

It works with captions in any language. If YouTube blocks the server, Gemini can transcribe the video, or you can paste a transcript.

| Key points and chapters | Quiz |
|---|---|
| ![Key points beside clickable chapters](assets/screenshots/notes.png) | ![Quiz question with feedback](assets/screenshots/quiz.png) |

**Limit:** very long videos are cut at 200,000 transcript characters by default. For the 10-hour course in these screenshots, that was about the first 40%. Raise `MAX_TRANSCRIPT_CHARS` to include more.

## Run it locally

You need Python 3.10 or newer and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Harshpoonia/lecturelens.git
cd lecturelens
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # Windows: copy .env.example .env
```

Add your key to `.env` as `GEMINI_API_KEY`, then start the app:

```bash
streamlit run app.py
```

Open http://localhost:8501 and paste a YouTube link.

Docker, Render and Streamlit Cloud steps are in [DEPLOYMENT.md](DEPLOYMENT.md). All settings are in [.env.example](.env.example).

## How it's built

Python, Streamlit and Google Gemini.

- `ui/` draws the screens. `modules/` holds the logic and doesn't import Streamlit.
- `prompts/` keeps every AI prompt in its own file.
- AI calls retry with backoff, and results are cached so reopening a video doesn't repeat the work.

The reasoning is in [DECISIONS.md](DECISIONS.md), and planned work is in [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md).

## Tests

```bash
pip install -r requirements-dev.txt
pytest -q
ruff check .
```
