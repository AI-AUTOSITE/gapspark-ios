# GapSpark — iOS App

> AI-powered app idea finder for indie developers and "vibe coders". Discover profitable app ideas from real App Store user pain points.

[![iOS](https://img.shields.io/badge/iOS-18%2B-blue.svg)](https://www.apple.com/ios/)
[![Swift](https://img.shields.io/badge/Swift-6-orange.svg)](https://swift.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![App Store](https://img.shields.io/badge/App%20Store-Download-0D96F6.svg)](https://apps.apple.com/app/id6780920353)

**📲 Now live on the App Store — [download GapSpark](https://apps.apple.com/app/id6780920353) (free, iOS 18+).**

## What is GapSpark?

GapSpark analyzes negative App Store reviews from popular apps to surface common user pain points — then helps you build the next great app to solve them.

**The pitch:** Stop guessing what app to build. Let real user frustrations guide you to your next profitable app idea.

## Features

- 🔍 **Unified Search** — Search across apps, topics, and keywords simultaneously
- 🎯 **AI-Analyzed Pain Points** — Real user complaints, intelligently summarized
- ✨ **Deep Dive Analysis** — On-demand Claude AI analysis with root causes, market opportunity, and competitor mapping (3 free per day)
- 💡 **App Idea Generation** — On-device AI (Foundation Models) generates buildable app concepts
- 🛠️ **Dev Prompt Generator** — Ready-to-paste prompts for Claude or Cursor
- 🔒 **Privacy First** — Sign in with Apple, minimal data collection
- 🌙 **Dark Mode** — System / Light / Dark appearance settings

## Architecture: 4-Layer Hybrid AI

| Layer | Technology | Available To |
|-------|-----------|--------------|
| **1. Backend Batch** | Cloudflare Workers AI (Llama 3.2 1B + DistilBERT) | All users |
| **2. On-Demand Deep** | Claude Haiku 4.5 API | All authenticated users (3/day) |
| **3. On-Device NLP** | NaturalLanguage framework | iOS 18+ |
| **4. On-Device AI Premium** | Foundation Models | iOS 26 + A17 Pro+ |

## Tech Stack

- **Language:** Swift 6
- **UI:** SwiftUI with `@Observable` pattern
- **Minimum iOS:** 18.0 (iPhone)
- **AI:** Foundation Models (iOS 26+), NaturalLanguage framework
- **Auth:** Sign in with Apple (AuthenticationServices)
- **Backend:** [gapspark-api](https://github.com/ai-autosite/gapspark-api) — Cloudflare Workers + D1

## Project Structure

```
GapSpark/
├── App/
│   ├── GapSparkApp.swift
│   └── ContentView.swift
├── Models/
│   ├── PainPoint.swift
│   ├── TrackedApp.swift
│   ├── User.swift
│   ├── DeepDive.swift
│   ├── AppIdea.swift
│   └── GenerableModels.swift       # @Generable structs (FM)
├── Services/
│   ├── APIService.swift            # Cloudflare Worker client
│   ├── AIService.swift             # Foundation Models wrapper
│   ├── NLService.swift             # NaturalLanguage helpers
│   ├── DebugSettings.swift         # Debug-only settings
│   └── MockDataProvider.swift      # Mock responses for testing
├── Utilities/
│   ├── KeychainHelper.swift
│   └── AppSettings.swift           # Color mode, etc.
└── Views/
    ├── Discover/
    ├── Ideas/
    └── Profile/
```

## Building

### Requirements
- macOS Sequoia 15.6+ (Tahoe 26.2 for full FM testing)
- Xcode 26+
- Apple Developer account (for Sign in with Apple capability)

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/ai-autosite/gapspark-ios.git
   cd gapspark-ios
   ```

2. Open in Xcode:
   ```bash
   open GapSpark/GapSpark.xcodeproj
   ```

3. Update signing in **Signing & Capabilities**:
   - Select your Team
   - Bundle Identifier is `com.gapspark.GapSpark` (you'll need to change this to your own)

4. Make sure **Sign in with Apple** capability is enabled.

5. Build and run on a physical device (Simulator does not support Sign in with Apple).

## Backend

The backend lives in a separate repo: **[ai-autosite/gapspark-api](https://github.com/ai-autosite/gapspark-api)**

By default this app talks to the production deployment at `https://gapspark-api.pricedrop-app.workers.dev`. To point at your own backend, edit `baseURL` in `Services/APIService.swift`.

## Debug Mode

Hidden debug panel for development testing:
1. Profile tab → Settings → tap **Version** label 7 times
2. Debug section appears with:
   - User state simulation (Not Signed In / Free / Pro)
   - Foundation Models availability override
   - Mock data toggle (offline testing)
   - Deep Dive counter reset
   - Live DB stats from production

The entire debug section is wrapped in `#if DEBUG` and excluded from App Store builds.

## Privacy

- No analytics, no tracking, no ads
- Sign in with Apple (with private email relay support)
- Foundation Models runs entirely on-device
- Backend processes only public App Store review data, never user data
- Claude API receives only public review text for Deep Dive analysis

See the [Privacy Policy](https://ai-autosite.github.io/gapspark-privacy/) for details.

## Status

✅ **Live on the App Store** — [download GapSpark](https://apps.apple.com/app/id6780920353) (free, iOS 18+). Actively maintained, with new review data analyzed automatically every day.

A public, read-only dashboard of the live dataset — pain-point count, analysis progress, and category breakdown — is at **[dashboard.defrust.com](https://dashboard.defrust.com)**.

## License

MIT — see [LICENSE](LICENSE).

---

Built by [AI AutoSite](https://github.com/ai-autosite) with Claude.
