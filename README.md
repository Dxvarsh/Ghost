# Ghost

Ghost is a small Windows overlay for interviews, calls and meetings. It listens, and when someone asks a question it shows you an answer. You can practise with it before and get a report after.

**[Download for Windows](https://github.com/Dxvarsh/Ghost/releases/latest/download/Ghost-Setup.exe)** (Windows 10 or 11, 64-bit, about 123 MB)

[User manual](https://dxvarsh.github.io/Ghost/) · [Manual as a PDF](https://dxvarsh.github.io/Ghost/Ghost-user-manual.pdf) · [All versions](https://github.com/Dxvarsh/Ghost/releases)

![The Ghost website, with a sample interview answer](images/website.png)

## What it does

- **Listens live** to your computer's sound, your microphone, or both.
- **Answers when they stop.** The first words usually appear about a second after the question ends.
- **Knows your resume.** Questions about you are answered from the resume and job description you add.
- **Shorter or More detail** rewrites the answer on screen.
- **Trains you first.** A practice interview where each question follows from your last answer. Read an answer aloud or use your own words, stop when you like, and get one report at the end.
- **Reads your screen** when you ask it to.
- **Keeps a history** on your PC, with a report for each session and export to a text file.

![Training: a question that follows from the last answer, an answer to read aloud, and what Ghost heard](images/training.png)

## Install

1. [Download Ghost-Setup.exe](https://github.com/Dxvarsh/Ghost/releases/latest/download/Ghost-Setup.exe) and open it. Nothing else needs to be installed.
2. Windows may warn about an unknown publisher, because the app is not signed yet. Choose **More info**, then **Run anyway**. To check the file first, compare its SHA-256 with the one on the [release page](https://github.com/Dxvarsh/Ghost/releases/latest).
3. Ghost opens on **Setup**. Add two free keys: one from [Google AI Studio](https://aistudio.google.com/apikey) and one from [Groq](https://console.groq.com/keys).
4. Open **About you** and add your resume as a PDF.
5. Pick a session type on **Home** and press **Start session**.

To update, quit Ghost with `Ctrl + Shift + Q` and run the new setup file.

## Main shortcuts

| Keys | What it does |
| --- | --- |
| `Ctrl + Shift + S` | Start or stop a session |
| `Ctrl + Shift + A` | Answer what was just said |
| `Ctrl + Shift + I` | Explain what is on the screen |
| `Ctrl + Shift + Enter` | Type a question |
| `Ctrl + Shift + C` | Click through the overlay |
| `Ctrl + Shift + H` | Hide or show Ghost |
| `Ctrl + Shift + Q` | Quit |

The rest are in the [manual](https://dxvarsh.github.io/Ghost/#shortcuts).

## Your data

- Your keys are encrypted by Windows and stay on your PC. So do your resume, settings and history.
- Live audio and screenshots go to Google. Questions, training answers and reports go to Groq with your resume and notes, or to Google when Gemini answers.
- On the free plan, Google may use this data to improve its products.

## Good to know

- AI can be wrong, or add a detail you never gave. Read an answer before you say it.
- Free keys have limits. When one model reaches its limit, Ghost uses another, which can be slower.
- Ghost asks Windows to keep its window out of screen shares, but apps differ. Try a test call first.
- Follow the rules of your interview, exam or workplace.

This repository holds the website and the installer. The app's source code is not published here.
