# 3-Minute Charge-Up

**An Android app that turns three minutes into a mood reset.** Tell it how you are breathing, how you feel and how you want to feel. It builds a short cinematic session around you: animated visuals, a synthesised soundtrack that follows your tempo, and guided breathing, styled after a culture you pick.

Built for students between lectures, before exams, or whenever the day needs a restart.

## How it works

1. **Check in:** choose your breathing, mental state, desired outcome, cultural style (Hindi, Tamil, Marathi, Rajasthani, Japanese and more) and environment, or describe the feeling in your own words.
2. **Generate:** Gemini returns a structured JSON script for the session. If the network or the API fails, a bundled offline script takes over, so a session always starts.
3. **Experience:** a full-screen, anime-inspired animated session with on-device synthesised audio whose tempo shifts with each phase.
4. **Look back:** every session is saved locally, and any of them can be replayed from History.

## Tech stack

| Layer | Used |
|---|---|
| UI | Kotlin, Jetpack Compose, Material 3, custom canvas animation |
| State | ViewModel + Kotlin coroutines and Flow |
| AI | Gemini API (JSON response mode) via OkHttp, with offline fallback |
| Audio | Real-time synthesis with `AudioTrack` (no audio files) |
| Storage | Room (session history) |
| Tests | JUnit, Robolectric, Compose screenshot test |

## Project structure

```
app/src/main/java/com/example/
├── MainActivity.kt          # Compose screens: onboarding, generating, session, history
├── ui/ChargeUpViewModel.kt  # app state and session flow
├── api/GeminiClient.kt      # Gemini request, JSON parsing, offline fallback
├── api/SoundEngine.kt       # tempo-driven audio synthesis
└── data/ChargeUpDatabase.kt # Room entity, DAO and repository
```

## Run it

Requires Android Studio and a device or emulator running Android 7.0 (API 24) or newer.

1. Clone the repo and open it in Android Studio.
2. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` to your own key. Never commit `.env`.
3. Run the `app` configuration.

Without a key the app still works using its offline sessions.

From the command line (JDK 17 or newer, Android SDK installed):

```bash
./gradlew assembleDebug        # APK in app/build/outputs/apk/debug/
./gradlew testDebugUnitTest    # unit and screenshot tests
```

## Status

Prototype, first built in Google AI Studio and extended by hand. A wellbeing aid, not a medical or therapeutic tool.
