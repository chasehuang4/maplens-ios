# MapLens — iOS App Plan

## What It Does

When a user is browsing a restaurant on the Google Maps app and taps Share,
they see "MapLens" in the share sheet. Tapping it opens a bottom sheet showing:

1. **Crowd Favorites** — dishes with strong positive sentiment across recent reviews
2. **Skip These** — dishes with strong negative sentiment
3. **Mixed** — dishes with divided opinions
4. **Latest Menu** — fetched from the restaurant's website, with source and date posted

---

## Technical Architecture

```
[Google Maps App]
      │ user taps Share
      ▼
[iOS Share Extension]  ← lives inside the MapLens app bundle
      │ extracts Google Maps URL
      │ parses restaurant name / place_id
      ▼
[Backend API]  ← hosted (Railway or Fly.io)
      ├── /analyze
      │     ├── Fetch reviews: Google Places API + Yelp Fusion API
      │     ├── Send reviews to Claude API
      │     │     └── Returns: per-dish sentiment, quotes, confidence score
      │     └── Cache result in Redis (6hr TTL)
      │
      └── /menu
            ├── Crawl restaurant website (from Places API "website" field)
            ├── Detect menu page (URL heuristics: /menu, /food, PDF links)
            ├── Parse HTML menu → structured items + prices
            ├── Text-based PDF → extract text server-side
            ├── Image or scanned PDF → return file URL to iOS
            │     └── iOS runs Apple Vision OCR → sends extracted text back
            └── Return: menu items, source URL, last-modified timestamp
```

---

## iOS App Structure

```
MapLensApp/
├── App/
│   ├── MapLensApp.swift          — app entry point (minimal, mostly settings)
│   ├── SettingsView.swift        — review recency window, cache clear
│   └── OnboardingView.swift      — explain share sheet setup to user
│
├── ShareExtension/
│   ├── ShareViewController.swift — receives URL from share sheet
│   ├── ExtensionViewModel.swift  — orchestrates API calls, state machine
│   └── Views/
│       ├── BottomSheetView.swift       — root container
│       ├── LoadingView.swift           — skeleton / spinner
│       ├── DishSentimentView.swift     — Favorites / Skip / Mixed sections
│       ├── MenuView.swift              — menu display with staleness banner
│       └── ErrorView.swift            — graceful failure states
│
└── Shared/
    ├── Models/
    │   ├── Restaurant.swift
    │   ├── DishSentiment.swift   — name, score, quote, mention count
    │   └── Menu.swift            — items, source_url, fetched_at
    ├── APIClient.swift           — URLSession calls to backend
    └── URLParser.swift           — extracts place_id / name from Maps URL
```

---

## Backend Structure

```
backend/
├── src/
│   ├── server.ts                 — Express app, routes
│   ├── routes/
│   │   ├── analyze.ts            — POST /analyze
│   │   └── menu.ts               — POST /menu
│   │
│   ├── services/
│   │   ├── googlePlaces.ts       — fetch place details + reviews
│   │   ├── yelp.ts               — fetch Yelp reviews (supplement)
│   │   ├── reviewAnalyzer.ts     — Claude API call, structured output
│   │   ├── menuCrawler.ts        — crawl website, detect menu page
│   │   ├── menuParser.ts         — HTML + PDF text extraction
│   │   └── cache.ts              — Redis get/set with TTL
│   │
│   └── prompts/
│       └── dishSentiment.ts      — Claude prompt template
│
├── package.json
└── Dockerfile
```

---

## Data Flow: Review Analysis

1. iOS sends `{ place_id, restaurant_name, address }` to `POST /analyze`
2. Backend fetches up to ~20 recent reviews from Google Places + Yelp
3. Backend sends reviews to Claude API with this structured prompt:

```
Given these reviews for [restaurant_name], extract every dish or menu item mentioned.
For each dish return:
- name: string
- sentiment: "positive" | "negative" | "mixed"
- confidence: 0.0–1.0
- positive_count: number
- negative_count: number  
- best_quote: string (most representative short quote)

Return JSON only. Ignore service/ambiance complaints — food only.
```

4. Claude returns structured JSON
5. Backend sorts by confidence × mention count, returns top results
6. iOS renders three sections: Favorites (positive ≥ 70%), Skip (negative ≥ 60%), Mixed (rest)

---

## Data Flow: Menu

1. iOS sends `{ place_id, website_url? }` to `POST /menu`
2. If no website_url, backend fetches it from Google Places API
3. Backend crawls homepage → finds menu page link
4. Four cases:
   - **HTML menu** → parse `<table>`, `<ul>`, structured text → return items + prices
   - **Text PDF** → extract with `pdf-parse` → return raw text + timestamp
   - **Image PDF or JPG** → return `{ type: "ocr_needed", file_url, fetched_at }`
5. If `ocr_needed`: iOS downloads file, runs Apple Vision `VNRecognizeTextRequest`
6. iOS sends extracted text back to `POST /menu/parse-ocr`
7. Backend uses Claude to structure OCR text into menu items
8. Return: `{ items[], source_url, fetched_at, method: "html"|"pdf"|"ocr" }`

---

## UI States

### Bottom Sheet — Loading
```
┌────────────────────────────┐
│  ▬▬▬▬▬▬▬▬▬▬▬              │  ← drag handle
│  Din Tai Fung              │
│  Analyzing 847 reviews...  │
│  ████████░░  80%           │
└────────────────────────────┘
```

### Bottom Sheet — Results
```
┌────────────────────────────┐
│  ▬▬▬▬▬▬▬▬▬▬▬              │
│  Din Tai Fung  ⭐ 4.6      │
├────────────────────────────┤
│  CROWD FAVORITES           │
│  👍 Xiao Long Bao          │
│     94% positive           │
│     "transcendent, get it" │
│                            │
│  👍 Truffle Fried Rice     │
│     81% positive           │
│     "worth the price"      │
├────────────────────────────┤
│  SKIP THESE                │
│  👎 Pork Chop Fried Rice   │
│     71% negative           │
│     "dry and overpriced"   │
├────────────────────────────┤
│  MIXED OPINIONS            │
│  〜 Scallion Pancake       │
│     55% positive           │
├────────────────────────────┤
│  LATEST MENU               │
│  📄 From restaurant website│
│     Posted 2 weeks ago     │
│  ⚠️  Google Maps menu is   │
│     8 months old           │
│  [View Menu ↗]             │
├────────────────────────────┤
│  Based on last 90 days     │
│  • 847 reviews analyzed    │
└────────────────────────────┘
```

### Menu Sheet (drill-in)
```
┌────────────────────────────┐
│  ← Menu                    │
│  From: dintaifung.com      │
│  Updated: Jan 14, 2025     │
├────────────────────────────┤
│  APPETIZERS                │
│  Xiao Long Bao      $14.50 │
│  Truffle Fried Rice $18.00 │
│  ...                       │
└────────────────────────────┘
```

---

## Build Phases

### Phase 1 — iOS Shell + URL Parsing (Week 1)
- [ ] Create Xcode project with Share Extension target
- [ ] Parse Google Maps URL formats to extract restaurant name / place_id
- [ ] Wire share extension → bottom sheet UI (static mock data)
- [ ] Onboarding screen explaining how to add to share sheet
- [ ] Goal: share sheet appears and opens bottom sheet with fake data

### Phase 2 — Backend Scaffold + Review Fetching (Week 2)
- [ ] Express + TypeScript backend on Railway
- [ ] Google Places API integration (place details + reviews)
- [ ] Yelp Fusion API integration (supplemental reviews)
- [ ] Redis cache layer
- [ ] `/analyze` endpoint returns raw reviews (no AI yet)
- [ ] iOS calls endpoint, renders raw review list
- [ ] Goal: real reviews appear in the app

### Phase 3 — Sentiment Extraction (Week 3)
- [ ] Claude API integration with structured dish sentiment prompt
- [ ] Parse and validate Claude JSON response
- [ ] Render Favorites / Skip / Mixed sections with quotes and scores
- [ ] Handle edge cases: no dishes found, all positive, non-English reviews
- [ ] Goal: real sentiment-aware dish breakdown

### Phase 4 — Menu Fetching (Week 4)
- [ ] Menu crawler: detect menu page from restaurant website
- [ ] HTML menu parser
- [ ] PDF text extraction (`pdf-parse`)
- [ ] Image/scanned PDF → return to iOS for Vision OCR
- [ ] Apple Vision OCR integration in iOS
- [ ] OCR text → Claude for structuring → menu items
- [ ] Staleness warning (compare Google Maps menu date vs website date)
- [ ] Goal: real menu with source and date

### Phase 5 — Polish + Edge Cases (Week 5)
- [ ] Loading skeletons, smooth animations, haptics
- [ ] Handle: restaurant has no website, menu not found, OCR low confidence
- [ ] Review recency filter (default 90 days, user can change to 6mo / 1yr)
- [ ] "Last analyzed X minutes ago" indicator
- [ ] TestFlight beta build

---

## APIs & Services

| Service | Purpose | Cost |
|---|---|---|
| Google Places API | Place details, website URL, 5 reviews | ~$0.017/call |
| Yelp Fusion API | Supplemental reviews | Free (500 calls/day) |
| Claude API (Haiku) | Dish sentiment extraction + OCR structuring | ~$0.001/analysis |
| Redis (Upstash) | Cache (6hr TTL per restaurant) | Free tier sufficient |
| Railway or Fly.io | Backend hosting | ~$5/mo |
| Apple Vision | On-device OCR (image menus) | Free (on-device) |

---

## Google Maps URL Formats to Handle

```
https://maps.app.goo.gl/XXXXX                    — short link (requires redirect follow)
https://www.google.com/maps/place/NAME/@lat,lng   — place URL with name
https://www.google.com/maps/place/NAME/data=...   — place URL with place_id in data param
https://maps.google.com/?cid=XXXX                 — CID format
```

Strategy: follow redirects to canonical URL, extract place name from path, use Places API
`findplacefromtext` to resolve to a `place_id`.

---

## Key Design Decisions

- **No login required** — works instantly on first use
- **Sentiment over frequency** — a dish mentioned 300 times negatively is a warning, not a recommendation
- **Source transparency** — always show where data came from and when
- **Honest about gaps** — "Menu not found" is better than showing stale data silently
- **OCR confidence threshold** — if Apple Vision confidence < 70%, show raw OCR output with a disclaimer rather than structured menu
- **Review recency** — default to last 90 days; surface the date range to user so they know what they're reading

---

## What's Out of Scope (v1)

- Android version
- Saved restaurants / history
- User accounts
- Push notifications
- Price range analysis
- Photo analysis from reviews
