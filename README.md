# FinanceCoach

A personal finance assistant app for students. Users can track their expenses, see where their money goes each month, and ask an AI assistant questions about budgeting and saving.

## Features

- **Sign up and log in** with Firebase Authentication
- **Track expenses:** add, view and delete monthly expenses
- **Spending summaries:** monthly totals and charts
- **AI finance coach:** a chatbot, powered by the OpenAI API, that answers budgeting and saving questions
- Clean, friendly mobile UI

## Tech stack

| Layer | Technology |
| --- | --- |
| Mobile app | Flutter (Dart) |
| Backend | Django |
| Authentication | Firebase Authentication |
| AI | OpenAI API |
| Tooling | Android Studio, Android Emulator |

## Project structure

```
app/        Flutter app (UI, expense tracking, charts)
backend/    Django backend and OpenAI integration
```

## Running it locally

**Prerequisites:** Flutter SDK, Android Studio with an Android Emulator, Python 3, and your own OpenAI API key.

1. Clone the repository:
   ```bash
   git clone https://github.com/AaronOShea/AI_FinanceCoach.git
   cd AI_FinanceCoach
   ```
2. Add your OpenAI key. Create `backend/key.env` containing your key. This file is git-ignored and must never be committed.
3. Start the Django backend. From the `backend` folder, install the Python dependencies, then run:
   ```bash
   python manage.py runserver
   ```
4. Run the app. Start an Android Emulator in Android Studio, then from the Flutter app folder run:
   ```bash
   flutter pub get
   flutter run
   ```
5. Sign up or log in once the app opens on the emulator.

## Testing

Tested manually on the Android Emulator, covering authentication, expense tracking and the AI assistant.

## Contributions

Built jointly by me and my project partner. We worked across the whole stack together: the Flutter app, the Django backend, Firebase authentication and the OpenAI integration.

## About

Developed as a team project for **CSC1049 (Year 3 Project)** in the B.Sc. in Computer Science at Dublin City University. The full submission also included documentation, a technical specification, a blog and a video walkthrough.
