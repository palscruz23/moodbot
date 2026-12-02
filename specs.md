# GriefBot — Specification
**Kiroween 2026 · Frankenstein Category**

---

## 1. Overview

GriefBot is a daily mood-aware music companion. It collects seemingly incompatible signals — your voice, the weather outside, your calendar load, and your device's battery state — feeds them to an LLM for mood synthesis, and returns a Spotify playlist tuned to how you actually feel right now.

The app is a **non-agentic pipeline**: every run is a single request/response cycle triggered by the user. No scheduled tasks, no background agents, no autonomous actions.

---

## 2. The Frankenstein Stitching

| Limb | Technology | Its original purpose |
|---|---|---|
| Voice | Web Speech API | Browser accessibility / screen readers |
| Weather | Open-Meteo API | Meteorology |
| Time | Server + client clock | Scheduling |
| Calendar load | Google Calendar API | Productivity |
| Battery state | Battery Status API | Device power management |
| Mood synthesis | OpenAI GPT-4o-mini | General text generation |
| Music playback | Spotify Web Playback SDK | Music streaming |

None of these was designed to know the others exist. That is the point.

---

## 3. System Architecture

```
Browser (HTML/JS)
    │
    ├── Web Speech API          → transcript
    ├── Battery Status API      → { level, charging }
    ├── Geolocation API         → { lat, lon }
    │
    └── POST /api/mood/analyze
              │
              ▼
        FastAPI Backend
              │
              ├── Open-Meteo API          (weather)
              ├── Google Calendar API     (calendar density)
              ├── OpenAI API              (mood synthesis)
              └── Spotify Web API         (track recommendations)
              │
              └── returns MoodResponse
                        │
                        ▼
                  Browser renders
                        │
                        └── Spotify Web Playback SDK  (playback)
```

---

## 4. Project Structure

```
griefbot/
├── main.py                        # FastAPI app entry point
├── requirements.txt
├── .env                           # secrets (never committed)
│
├── routers/
│   ├── auth.py                    # Google + Spotify OAuth flows
│   ├── mood.py                    # POST /api/mood/analyze
│   ├── calendar.py                # GET /api/calendar/summary
│   └── weather.py                 # GET /api/weather
│
├── services/
│   ├── weather_service.py         # Open-Meteo client
│   ├── calendar_service.py        # Google Calendar client
│   ├── mood_service.py            # OpenAI mood synthesis
│   └── spotify_service.py         # Spotify recommendations + playlist
│
├── models/
│   ├── request_models.py          # Pydantic input schemas
│   └── response_models.py         # Pydantic output schemas
│
├── db/
│   ├── database.py                # SQLite setup (SQLAlchemy)
│   └── models.py                  # ORM models
│
└── static/
    ├── index.html                 # Single-page frontend
    ├── app.js                     # Voice, battery, geolocation, OAuth UI
    └── style.css
```

---

## 5. Data Flow

### 5.1 Full request pipeline

```
1. User opens app → browser requests mic + geolocation permissions
2. User clicks "Check In" → browser reads battery level + charging state
3. User speaks → Web Speech API transcribes to text
4. Browser POSTs to /api/mood/analyze:
   {
     transcript: string,
     battery:   { level: float, charging: bool } | null,
     location:  { lat: float, lon: float } | null,
     timestamp: ISO 8601 string
   }

5. Backend fetches in parallel:
   a. Open-Meteo: temperature, weather condition, wind speed, humidity
   b. Google Calendar: today's events (count, total duration, keywords)

6. Backend calls OpenAI with a structured prompt containing all signals
   → returns mood_score, mood_label, mood_reasoning

7. Backend maps mood to Spotify audio features:
   → valence, energy, tempo, acousticness, danceability

8. Backend calls Spotify Recommendations API
   → returns up to 20 tracks

9. Backend returns MoodResponse to browser

10. Browser renders mood card + track list
11. Spotify Web Playback SDK plays tracks (Premium) or 30s previews (free)
```

### 5.2 Mood synthesis prompt structure

```
You are a mood analyst. Given the following signals, produce a mood score
from -1.0 (very negative) to +1.0 (very positive), a mood label, and
2-3 sentences of reasoning.

SIGNALS:
- User transcript: "{transcript}"
- Current time: {hour}:00, {day_of_week}
- Weather: {condition}, {temperature}°C, humidity {humidity}%
- Calendar today: {event_count} events, {total_hours}h of meetings,
  keywords: [{event_titles}]
- Device battery: {battery_percent}% and {charging_state}

Respond in JSON:
{
  "mood_score": float,
  "mood_label": string,
  "reasoning": string
}
```

### 5.3 Mood → Spotify audio feature mapping

| Mood label | valence | energy | tempo | acousticness |
|---|---|---|---|---|
| energetic | 0.8 | 0.9 | 140 | 0.1 |
| happy | 0.8 | 0.7 | 120 | 0.2 |
| calm | 0.6 | 0.3 | 80 | 0.7 |
| reflective | 0.4 | 0.2 | 70 | 0.8 |
| stressed | 0.3 | 0.7 | 130 | 0.1 |
| melancholic | 0.2 | 0.2 | 65 | 0.8 |
| exhausted | 0.3 | 0.1 | 60 | 0.9 |

mood_score also nudges valence ± 0.2 from the label baseline.

---

## 6. API Endpoints

### 6.1 Authentication

| Method | Path | Description |
|---|---|---|
| GET | `/api/auth/google/login` | Redirect to Google OAuth consent screen |
| GET | `/api/auth/google/callback` | Handle Google OAuth callback, store tokens |
| GET | `/api/auth/spotify/login` | Redirect to Spotify OAuth consent screen |
| GET | `/api/auth/spotify/callback` | Handle Spotify OAuth callback, store tokens |
| GET | `/api/auth/status` | Return which accounts are connected for session |
| POST | `/api/auth/logout` | Clear session tokens |

### 6.2 Core

| Method | Path | Description |
|---|---|---|
| POST | `/api/mood/analyze` | Main pipeline endpoint |
| GET | `/api/calendar/summary` | Fetch today's Google Calendar density |
| GET | `/api/weather` | Fetch weather for given lat/lon |

### 6.3 Request / Response schemas

**POST /api/mood/analyze — Request**
```json
{
  "transcript": "I had back to back meetings and I'm exhausted",
  "battery": { "level": 0.18, "charging": false },
  "location": { "lat": 51.5074, "lon": -0.1278 },
  "timestamp": "2026-10-31T21:03:00Z"
}
```

**POST /api/mood/analyze — Response**
```json
{
  "mood": {
    "score": -0.6,
    "label": "exhausted",
    "reasoning": "Back-to-back meetings on a Friday evening, 18% battery not charging, and overcast cold weather all point to depletion. The user's own words confirm it."
  },
  "context": {
    "weather": {
      "condition": "overcast",
      "temperature_c": 9.2,
      "humidity_pct": 78,
      "wind_kph": 14
    },
    "calendar": {
      "event_count": 7,
      "total_duration_hours": 5.5,
      "keywords": ["sprint review", "1:1", "planning"]
    },
    "battery": { "level": 0.18, "charging": false },
    "time": { "hour": 21, "day_of_week": "Friday" }
  },
  "tracks": [
    {
      "id": "spotify:track:xxx",
      "name": "Track Name",
      "artist": "Artist Name",
      "album": "Album Name",
      "preview_url": "https://p.scdn.co/...",
      "spotify_uri": "spotify:track:xxx",
      "album_art_url": "https://i.scdn.co/..."
    }
  ],
  "spotify_premium": true,
  "audio_features": {
    "valence": 0.28,
    "energy": 0.12,
    "tempo": 62,
    "acousticness": 0.88
  }
}
```

---

## 7. Authentication & Sessions

- Sessions managed via **signed cookies** (FastAPI + itsdangerous)
- Tokens stored in **SQLite** per user session
- Google OAuth scopes: `openid`, `email`, `https://www.googleapis.com/auth/calendar.readonly`
- Spotify OAuth scopes: `streaming`, `user-read-email`, `user-read-private`, `user-modify-playback-state`
- Token refresh handled transparently on each request
- Multiple users supported — each session is isolated

---

## 8. Database Schema

```sql
-- users table
CREATE TABLE users (
  id                      TEXT PRIMARY KEY,   -- UUID
  email                   TEXT UNIQUE NOT NULL,
  google_access_token     TEXT,
  google_refresh_token    TEXT,
  google_token_expiry     DATETIME,
  spotify_access_token    TEXT,
  spotify_refresh_token   TEXT,
  spotify_token_expiry    DATETIME,
  spotify_product         TEXT,               -- "premium" or "free"
  created_at              DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- mood_logs table
CREATE TABLE mood_logs (
  id                  TEXT PRIMARY KEY,       -- UUID
  user_id             TEXT REFERENCES users(id),
  timestamp           DATETIME NOT NULL,
  transcript          TEXT,
  mood_score          REAL,
  mood_label          TEXT,
  mood_reasoning      TEXT,
  weather_data        TEXT,                   -- JSON blob
  calendar_data       TEXT,                   -- JSON blob
  battery_data        TEXT,                   -- JSON blob
  audio_features      TEXT,                   -- JSON blob
  created_at          DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 9. External Services & Configuration

### 9.1 Environment variables (.env)

```env
# App
SECRET_KEY=                        # for signed cookies
BASE_URL=http://localhost:8000

# OpenAI
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:8000/api/auth/google/callback

# Spotify OAuth
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
SPOTIFY_REDIRECT_URI=http://localhost:8000/api/auth/spotify/callback
```

### 9.2 External API notes

| Service | Auth | Rate limit | Cost |
|---|---|---|---|
| Open-Meteo | None | 10,000/day free | Free |
| Google Calendar | OAuth 2.0 | 1,000,000 requests/day | Free |
| OpenAI gpt-4o-mini | API key | varies | ~$0.001/analyze call |
| Spotify Web API | OAuth 2.0 | 300 req/min rolling | Free |
| Spotify Web Playback SDK | OAuth 2.0 | — | Free (Premium for full tracks) |

---

## 10. Frontend Behaviour

### 10.1 Connection screen
- Shown on first visit
- Buttons: "Connect Google Calendar", "Connect Spotify"
- Both must be connected before proceeding
- Shows account email once connected

### 10.2 Check-in screen
- Single "Check In" button
- On click:
  1. Requests microphone permission if not granted
  2. Reads battery level via `navigator.getBattery()`
  3. Reads location via `navigator.geolocation`
  4. Starts voice recording (Web Speech API)
  5. User speaks; transcript shown in real time
  6. User clicks "Done" or silence detected after 5s
  7. POST to `/api/mood/analyze`
  8. Loading state shown during API call

### 10.3 Result screen
- Mood card: label, score (visualised as a colour gradient), reasoning paragraph
- Context chips: weather icon + temp, calendar event count, battery percentage
- Track list: album art, track name, artist, play button
- Spotify player bar at bottom (Web Playback SDK or preview audio element)
- Spotify Premium badge if full playback, "30s preview" label if not
- "Check In Again" button returns to check-in screen

### 10.4 Graceful fallbacks

| Failure | Fallback behaviour |
|---|---|
| Mic permission denied | Text input field shown instead |
| Battery API not supported | Battery omitted from mood prompt, no error shown |
| Geolocation denied | Weather section omitted, user shown "No weather data" |
| Google Calendar disconnected | Calendar section omitted from prompt |
| Spotify free account | 30s preview via `<audio>` element |
| Spotify token expired | Silent refresh; re-auth prompt if refresh fails |
| OpenAI API error | Generic error message, suggest retry |

---

## 11. Mood Analysis Signal Weights

The LLM receives all signals in the prompt. No hardcoded weights — the model reasons contextually. However, the prompt instructs it to treat signals with the following **priority order** when they conflict:

1. User transcript (highest — explicit self-report)
2. Calendar load (behavioural evidence)
3. Weather (ambient/environmental)
4. Time of day + day of week (contextual)
5. Battery state (device proxy, lowest weight)

---

## 12. Non-Goals (out of scope for this spec)

- No scheduled/autonomous check-in reminders
- No background agents or multi-agent coordination
- No mood trend analysis or history dashboard
- No playlist saved to Spotify account
- No Gmail integration
- No mobile app (web only)
- No Apple Health / Samsung Health / step tracker
- No Slack/Discord integrations

---

## 13. Local Development Setup

```bash
# 1. Clone and create virtualenv
python -m venv .venv && source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Copy and fill in environment variables
cp .env.example .env

# 4. Run the development server
uvicorn main:app --reload --port 8000

# 5. Open browser
open http://localhost:8000
```

---

## 14. Implementation Order

1. Project scaffold (FastAPI app, routers, models, db setup)
2. Auth flows (Google OAuth + Spotify OAuth + session management)
3. Weather service (Open-Meteo, no auth)
4. Calendar service (Google Calendar API)
5. Mood service (OpenAI prompt + response parsing)
6. Spotify service (recommendations + audio feature mapping)
7. Mood router (`POST /api/mood/analyze` wiring all services)
8. Frontend (connection screen → check-in screen → result screen)
9. Spotify Web Playback SDK integration
10. Graceful fallbacks (battery, geolocation, mic, free-tier Spotify)
