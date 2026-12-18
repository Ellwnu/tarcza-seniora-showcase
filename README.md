# Tarcza Seniora (Senior Shield)

An Android app that teaches older adults in Poland to recognise scam text messages, calls and e-mails, and warns them about new scam methods as they appear.

> This repository is a **showcase**: it describes how the app is designed, secured and built. The product code lives in a private repository.

## Why

My parents are in their mid-seventies and early eighties. Before writing any code I gave them a short test with ten real-looking messages: they scored **5/10 and 6/10**, roughly the level of guessing. Scam warnings in Poland are public (CERT Polska, the police, banks), but they are scattered, written for experts and rarely practised. Tarcza Seniora turns them into short, calm exercises in plain Polish.

## What it does

| Feature | How it works |
|---|---|
| **Daily exercise** | 5 questions, about 3 minutes; questions answered wrongly come back first |
| **Tests by channel** | SMS, phone call, e-mail, BLIK and Messenger; 60 questions with explanations and "how to spot it" lists |
| **Realistic messages** | each question looks like a real SMS bubble or incoming call; text can be read aloud |
| **Check a website** | paste a link or a whole SMS; the address is matched **on the phone** against the CERT Polska warning list |
| **Alerts** | short, plain-language descriptions of new scam methods with "what to do" steps and a check question |
| **"Someone scammed me"** | four verified steps: block the card, change passwords, forward the SMS to 8080, call 112 |

Designed for seniors: large type (Atkinson Hyperlegible, Lexend), 64 px buttons, blue/orange instead of red/green (colour-blind safe), no accounts, no ads.

<!-- Screenshots: add 3–4 images from the APK (Start, exercise, answer, alert). -->

## Architecture

```mermaid
flowchart LR
  subgraph Phone["Phone: no account, no personal data"]
    Q["Exercises<br/>60 questions"]
    P["Progress<br/>local JSON file"]
    W["Check a website<br/>on-device lookup"]
    A["Alerts<br/>offline copy"]
  end
  CERT["CERT Polska<br/>public warning list"] -->|"max once a day"| W
  Q --> P
  SB["Supabase (EU)<br/>alerts + paywall switch<br/>Row Level Security"] -->|"read-only key"| A
```

| Layer | Technology |
|---|---|
| App | React Native 0.88, Expo SDK 58, Expo Router, expo-file-system, expo-speech |
| Alerts backend | Supabase (Postgres, EU region) with Row Level Security |
| Builds | EAS Build (installable test APK, signing key kept in Expo) |
| Quality | ESLint, content checker (Node.js), GitHub Actions |

## Security by design

- **Secrets never reach Git.** A gitleaks pre-commit hook blocks commits with keys or passwords, and GitHub Actions scans the full history on every push.
- **The app holds only a read-only key.** Alerts are served from Supabase with a publishable key; Row Level Security allows reading published alerts only. Insert and update attempts with that key return `permission denied` (tested).
- **The paywall is enforced by the database, not the app.** A one-row switch decides whether full alert content is readable; unpacking the app does not unlock anything.
- **Real scam addresses, safely.** Exercises use real addresses from the CERT Polska list (for example `program-lojalnosciowy[.]life`) so seniors learn the true patterns. A checker verifies that every address is on the list **and no longer resolves in DNS**; it runs on every push and **every Monday**, so a domain that comes back to life is caught. In the app addresses cannot be tapped or copied.
- **"Check a website" never says "safe".** An address that is not on the warning list is shown as *unknown, be careful*, because absence from a list proves nothing.
- **Privacy.** No accounts, names or analytics. Progress and checked addresses never leave the phone; the only network calls are the alerts download and the public CERT list.

## Key decisions

Each decision is recorded as an Architecture Decision Record (context, options, consequences):

| ADR | Decision |
|---|---|
| 001 | Android first, built with Expo and Expo Router |
| 002 | Learning progress in a local JSON file (after a native module failed on a real phone) |
| 003 | Real but inactive scam addresses from CERT Polska, verified automatically |
| 004 | Paid alerts released by a server-side check, with a paywall switch |
| 005 | "Check a website" runs on the device and never says "safe" |

## Status

- ✅ Exercises, tests by channel, progress, read-aloud, "check a website", help screen
- ✅ Alerts from Supabase with offline copy; first real alert published (CERT Polska warning, Dec 2026)
- ✅ Test APK for family testing; CI with secret scanning and address checks
- ⏳ Push notifications, Google Play release, optional paid tier

## How it was built

Built by one person learning mobile development, with Claude Code (Anthropic) as an AI pair programmer. Every product decision, every alert and every question was reviewed and approved by a human before release.

## Contact

tarczaseniora.kontakt@gmail.com
