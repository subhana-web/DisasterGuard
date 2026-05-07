<div align="center">

# 🛡️ DisasterGuard
### AI-Powered Disaster Management & Emergency Response App

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)](https://flutter.dev)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-API-orange?style=flat)](https://openweathermap.org/api)
[![Google Maps](https://img.shields.io/badge/Google%20Maps-API-4285F4?style=flat&logo=googlemaps&logoColor=white)](https://developers.google.com/maps)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Final Year Project — BS Computer Science, Rawalpindi Women University (2025)**

[Features](#-features) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [Setup](#-getting-started) • [Screenshots](#-screenshots)

</div>

---

## 📖 Overview

DisasterGuard is a real-time disaster management mobile application built with Flutter and Python. It provides AI-powered safety guidance, live weather and alert monitoring, geospatial mapping of disaster zones, and post-disaster rehabilitation support — all designed to function reliably even under low-bandwidth or offline conditions.

The app addresses a critical gap in disaster preparedness tools available to users in South Asia, where disasters like earthquakes and floods frequently affect millions with limited access to timely, localized information.

---

## ✨ Features

### 🌐 Real-Time Disaster Alerts
- Live disaster alerts with severity classification (Low / Medium / High / Critical)
- Push notifications via `flutter_local_notifications` for immediate user awareness
- Background monitoring service that runs even when the app is closed
- Earthquake-specific alert testing module for simulation

### 🗺️ Geospatial Mapping
- Google Maps integration with custom disaster zone markers and polygons
- Real-time user location tracking via `geolocator`
- Nearby emergency services displayed on map (hospitals, pharmacies, shelters)
- Impact radius visualization around disaster epicenters

### 🤖 AI-Powered Safety Tips
- Location-aware, disaster-specific safety tips generated via **Mistral 7B** (OpenRouter API)
- Dynamic tip generation based on disaster type + user's current GPS coordinates
- Graceful fallback to static tips when AI service is unavailable

### 🌤️ Weather Monitoring with Offline Fallback
- Live weather data via OpenWeatherMap API (current conditions + hourly forecast)
- **Smart caching**: last-known weather data served from local storage when offline
- Reverse geocoding via Google Maps API to display human-readable location names
- Network connectivity detection using `connectivity_plus`

### 📊 Population Impact Analysis
- Offline Python-ported impact analysis engine estimating affected population
- Disaster-type resource requirement calculator (water, food, medical kits, shelter)
- Severity-based multipliers for realistic resource estimation
- Fallback population database for offline use

### 🧠 Mental Health & Rehabilitation
- Post-disaster mental health video library (YouTube API integration)
- AI-generated rehabilitation advice via OpenRouter
- Physical therapy guides for earthquake and flood survivors
- Categorized content for trauma recovery, psychological first aid, and rebuilding

### 💬 Community Chat (Voice-Enabled)
- Real-time community messaging for disaster-affected users
- **Speech-to-text** input via `speech_to_text` package
- **Text-to-speech** output via `flutter_tts` for accessibility
- Multi-language support
- Animated mic interface with pulse feedback

### 🎮 VR Disaster Training
- YouTube 360° video search for immersive disaster simulation training
- Searchable library of disaster preparedness simulations
- Helps users mentally prepare for emergency scenarios

### 📚 Disaster Preparedness Guide
- Curated guides from authoritative sources: Red Cross, FEMA, WHO, Ready.gov, ReliefWeb
- In-app WebView browser for seamless reading

### 🆘 Emergency Contacts
- Local emergency contact management with persistent Hive storage
- Quick-dial functionality for critical moments

---

 ## 📱 Screenshots
 <img width="1128" height="376" alt="Disaster Guard" src="https://github.com/user-attachments/assets/0dc0959c-4684-458b-9348-7b0101dc3130" />


## 🏗️ Architecture

```
DisasterGuard/
├── lib/
│   ├── main.dart                          # App entry, Hive init, splash screen
│   ├── homescreen.dart                    # Main nav + disaster guide
│   ├── firstscreen.dart                   # Onboarding flow
│   ├── display_alerts.dart                # Real-time alert display
│   ├── realtimealerts_severity_screen.dart # Severity classification UI
│   ├── geospatial_map.dart                # Google Maps + markers + polygons
│   ├── weather_screen.dart                # Live weather dashboard
│   ├── weather_service.dart               # API calls + offline caching logic
│   ├── weather_cache.dart                 # Local weather cache
│   ├── weather_widget.dart                # Reusable weather UI component
│   ├── weather_summary_service.dart       # Summary generation
│   ├── notification_service.dart          # Local push notifications
│   ├── background_service.dart            # Background alert monitoring
│   ├── emergency_service.dart             # Emergency response logic
│   ├── emergency_contacts_screen.dart     # Contact management (Hive)
│   ├── mental_health_screen.dart          # Mental health video + AI advice
│   ├── physical_health_screen.dart        # Physical rehabilitation content
│   ├── RehabilitationScreen.dart          # Rehabilitation hub
│   ├── vr_disaster_training.dart          # 360° VR training videos
│   ├── speech_screen.dart                 # Voice interface
│   ├── VideosScreen.dart                  # Video player
│   ├── guide_page.dart                    # Preparedness guides
│   ├── earthquake_test_alert.dart         # Alert simulation/testing
│   ├── news_scraper.dart                  # News aggregation
│   ├── openrouter_ai_helper.dart          # OpenRouter AI base helper
│   ├── google_fonts.dart                  # Font config
│   ├── Personalized Alert System Implementation.dart
│   ├── screens/
│   │   └── community_chat.dart            # Voice-enabled community chat
│   └── services/
│       ├── ai_safety_tips_service.dart    # AI tips via OpenRouter/Mistral
│       ├── ai_video_helper.dart           # AI video recommendations
│       ├── chat_service.dart              # Chat backend logic
│       ├── location_ai_helper.dart        # Location-aware AI queries
│       ├── offline_analysis_service.dart  # Python-ported impact analysis
│       └── rehab_ai_helper.dart           # Rehabilitation AI advice
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Flutter (Dart) |
| **AI / LLM** | Mistral 7B via OpenRouter API |
| **Maps** | Google Maps Flutter, Geolocator |
| **Weather** | OpenWeatherMap API |
| **Notifications** | flutter_local_notifications |
| **Local Storage** | Hive (NoSQL), SharedPreferences |
| **Offline Analysis** | Python-ported Dart engine |
| **Voice** | speech_to_text, flutter_tts |
| **Video** | YouTube Data API v3, youtube_player_flutter |
| **Networking** | http, connectivity_plus |
| **Animations** | animations package, AnimationController |

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK `>=3.0.0`
- Dart `>=3.0.0`
- Android Studio or VS Code with Flutter extension
- Google Maps API key
- OpenWeatherMap API key
- OpenRouter API key (free tier available)
- YouTube Data API v3 key

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/subhana-web/disasterguard.git
cd disasterguard

# 2. Install dependencies
flutter pub get

# 3. Add your API keys
# Open the following files and replace the empty API key strings:
#   lib/weather_service.dart        → OpenWeatherMap key
#   lib/services/ai_safety_tips_service.dart → OpenRouter key
#   lib/vr_disaster_training.dart   → YouTube API key
#   lib/geospatial_map.dart         → Google Maps key (also set in AndroidManifest.xml)

# 4. Run the app
flutter run
```

### API Keys Setup

| File | Key Required |
|------|-------------|
| `lib/weather_service.dart` | OpenWeatherMap API |
| `lib/services/ai_safety_tips_service.dart` | OpenRouter (Mistral 7B) |
| `lib/vr_disaster_training.dart` | YouTube Data API v3 |
| `android/app/src/main/AndroidManifest.xml` | Google Maps Android API |

---

## 📡 Key Technical Decisions

**Offline-First Design** — All weather and alert data is cached locally using Hive and SharedPreferences. When connectivity is lost, the app falls back to cached data rather than crashing or showing errors. The population impact analysis engine was ported from Python to Dart specifically to run without any network dependency.

**AI at the Edge** — Rather than building a custom ML model, the app integrates Mistral 7B via OpenRouter's free API tier, keeping the app lightweight while still delivering intelligent, context-aware safety tips tailored to the user's GPS coordinates and disaster type.

**Network Resilience** — The `WeatherService` checks connectivity before every API call using `connectivity_plus`. If offline, it serves cached data. If the API call fails despite connectivity, it still falls back to cache. This three-layer fallback ensures the app remains useful in unstable network environments common during actual disasters.

---

## 👩‍💻 About the Developer

Built by **Syeda Subhana** — Full Stack Developer at Ora-Tech Systems, BS CS Graduate from Rawalpindi Women University.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/syeda-subhana-wasim-93b6aa26a)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:subhanasyeda009@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/subhana-web)

---
---

<div align="center">
  <sub>Built with Flutter 💙 | Final Year Project 2025 | Rawalpindi Women University</sub>
</div>
