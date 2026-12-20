# MediAware

An Android health companion app with a Bengali-language UI. It helps patients manage prescriptions and medicine reminders, understand lab reports, prepare for doctor visits, and keep a personal health timeline. Gemini AI is used for explanations and guidance.

## Features

- **Medicine reminders**: alarm-based reminders with full-screen alerts and a reminder manager
- **Prescriptions**: capture prescriptions with the camera and track medicine history
- **Lab report analysis**: capture a report, verify the scanned (OCR) text, and get an AI-generated explanation in Bengali
- **Symptom checker**: guided symptom selection, follow-up questions, and emergency alerts
- **Consultation prep**: visit preparation, test-prep guides, suggested questions for the doctor, and consultation summaries
- **Doctor chambers**: save and manage doctor chamber details
- **Health timeline**: one history of reports, prescriptions, and visits
- **Voice support**: text-to-speech readout
- **Privacy**: encrypted local database (SQLCipher) and biometric lock

## Tech stack

| Layer | Tools |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Architecture | Multi-module (`core/*`, `features/*`), MVI-style `BaseViewModel` |
| DI | Hilt |
| Storage | Room + SQLCipher, DataStore |
| Camera | CameraX |
| AI | Google Gemini |
| Other | Coroutines, Kotlinx Serialization, Biometric, Timber |

## Project structure

```
app/                 Application entry point and navigation
core/
  common/            Shared utilities and Gemini AI client
  model/             Domain models
  database/          Room database (encrypted)
  designsystem/      Theme and shared Compose components
  voice/             Text-to-speech
features/
  auth/ home/ alarm/ prescription/ report/ symptom/
  consultation/ chamber/ history/ settings/
```

## Getting started

1. Clone the repo and open it in Android Studio.
2. Add your Gemini API key to `local.properties`:
   ```properties
   GEMINI_API_KEY=your_key_here
   ```
3. Sync Gradle and run the `app` configuration on a device or emulator (Android 7.0, API 24+).
