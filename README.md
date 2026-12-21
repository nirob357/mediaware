# MediAware

A Bengali-language Android health companion built with Kotlin and Jetpack Compose for managing prescriptions, lab reports, symptom checks, doctor visits, and encrypted personal health records.

## Overview

MediAware organizes day-to-day patient workflows inside a multi-module Android application (`app`, `core/*`, and `features/*`). Patients can scan prescriptions and lab reports with CameraX and on-device OCR, review structured explanations generated through the Google Gemini API in Bengali, prepare questions before consultations, maintain doctor chamber details, and browse a unified health timeline. Local records are stored in a Room database encrypted with SQLCipher and protected by optional biometric and PIN locks.

## Features

- **Prescriptions**: Capture prescription photos with CameraX, run ML Kit text recognition, and maintain medicine history.
- **Lab Report Analysis**: Scan lab reports, review extracted OCR text, and view Bengali explanations generated via Gemini AI.
- **Symptom Checker**: Guided symptom selection with follow-up prompts and emergency-alert guidance.
- **Consultation Preparation**: Visit preparation checklists, test-prep guides, suggested doctor questions, and consultation summaries.
- **Follow-Up Reminders**: Scheduled consultation follow-up notifications handled via `FollowUpReminderScheduler` and `FollowUpReminderReceiver` (`core/common/alarm`).
- **Doctor Chambers**: Save and manage doctor chamber locations, schedules, and details.
- **Health Timeline**: Combined chronological view of prescriptions, reports, and visits.
- **Voice Readout**: Android `TextToSpeech` playback configured with `bn-BD` / `bn` locale fallback.
- **Local Privacy & Security**: SQLCipher-encrypted Room database, AndroidX Biometric authentication, and PIN lock support (`PinSecurityManager`).

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Language & Runtime | Kotlin 2.2.10, Coroutines 1.10.2, Java 17 |
| UI & Navigation | Jetpack Compose (BOM 2026.02.01), Material 3, Navigation Compose 2.9.0 |
| Architecture & DI | Multi-module (`core/*`, `features/*`), MVI-style `BaseViewModel`, Hilt 2.60.1 |
| Persistence & Security | Room 2.7.1, SQLCipher 4.5.4, DataStore Preferences 1.1.2, AndroidX Biometric 1.1.0 |
| Camera & OCR | CameraX 1.4.1, Google ML Kit Text Recognition 16.0.1 |
| AI & Voice | Google Gemini REST API (`GeminiAiClient`), Android `TextToSpeech` |
| Serialization & Logging | Kotlinx Serialization 1.8.1, Timber 5.0.1 |
| Build Tooling | Android Gradle Plugin 9.3.3, Gradle 9.5.0, KSP |

## Project Structure

```text
app/                    Application entry point, Hilt setup, and navigation host
core/
  common/               BaseViewModel, GeminiAiClient, follow-up reminder scheduler/receiver, PIN & settings managers
  database/             Room entities, DAOs, and SQLCipher database setup
  designsystem/         Compose theme and shared UI components
  model/                Shared domain models
  voice/                Voice guidance and text-to-speech module
features/
  auth/                 PIN, biometric, and sign-in flows
  chamber/              Doctor chamber management
  consultation/         Consultation prep, questions, and summaries
  history/              Unified health timeline
  home/                 Main dashboard and quick navigation
  prescription/         Prescription capture, OCR, and medicine tracking
  report/               Lab report scanning, OCR verification, and explanations
  settings/             App preferences and audio guidance controls
  symptom/              Symptom checker and follow-up flow
  alarm/                Full-screen alarm module (present on disk; currently excluded from Gradle build)
```

> **Note:** `:features:alarm` contains `AlarmAlertActivity`, `AlarmAlertViewModel`, `AlarmBroadcastReceiver`, and `BootReceiver`, but is not currently included in `settings.gradle.kts` or `app/build.gradle.kts`. Active consultation follow-up reminders are wired through `core/common/alarm/`.

## Getting Started

### Prerequisites

- Android Studio compatible with AGP 9.3.3 and Gradle 9.5.0
- JDK 17
- Android SDK (compileSdk / targetSdk 37, minSdk 24)
- A Google Gemini API key for AI-powered explanations

### Build & Run

1. Clone the repository:

   ```bash
   git clone https://github.com/nirob357/mediaware.git
   cd mediaware
   ```

2. Open the project in Android Studio.

3. Add your API configuration to `local.properties` in the project root (gitignored):

   ```properties
   GEMINI_API_KEY=your_gemini_api_key
   GOOGLE_WEB_CLIENT_ID=your_google_web_client_id
   ```

   `GEMINI_API_KEY` is required for Gemini AI requests in `core/common`. `GOOGLE_WEB_CLIENT_ID` is optional and defaults to an empty string if omitted.

4. Review the `layout.buildDirectory` override in root `build.gradle.kts`. It redirects build outputs to a machine-specific Linux cache directory to avoid NTFS parallel file-locking issues; adjust or remove that block when building in a different environment.

5. Sync Gradle and run the `app` configuration on an Android device or emulator running Android 7.0 (API 24) or higher.
