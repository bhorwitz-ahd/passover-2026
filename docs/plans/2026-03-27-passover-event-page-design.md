# Passover 2026 Event Page — Design Doc

**Date:** 2026-03-27
**Event:** Passover 2026 in New Orleans, April 3-5

## Overview

A single-page static website hosted on GitHub Pages (`bhorwitz-ahd/passover-2026`) for sharing the Passover gathering schedule and photos with family.

## Features

### 1. Event Itinerary (Google Calendar Embed)
- Embedded Google Calendar iframe showing April 3-5, 2026
- Displays events from benjamin.horwitz@gmail.com calendar and Horwitz family calendar
- Family members with edit access can add events directly in the embed
- No API key or Google Cloud setup needed

### 2. Photo Sharing (Shared Google Photos Album)
- Prominent "View & Add Photos" button linking to a shared Google Photos album
- Optional: manually add a few preview thumbnail images after the event starts
- Guests click through to the album to view and contribute photos

### 3. Page Layout
1. **Hero** — "Passover 2026" title, "New Orleans" subtitle, "April 3-5" dates
2. **Schedule** — Google Calendar iframe embed (day view or 3-day view for Apr 3-5)
3. **Photos** — Section with album link button and optional thumbnails
4. **Footer** — Simple, minimal

## Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | None (plain HTML/CSS/JS) | 3-day event page, no build tools needed |
| Hosting | GitHub Pages | Free, simple, push-to-deploy |
| Calendar | Google Calendar iframe embed | No API key, guests can add events with edit access |
| Photos | Shared Google Photos album link | No API, works immediately, guests contribute directly |
| Styling | Embedded CSS, Google Fonts (Inter) | No dependencies, fast load |

## Design

- **Palette:** Warm tones — deep navy/midnight blue (#1a1a2e), gold accent (#d4a843), cream background (#faf8f5), white cards
- **Typography:** Inter (Google Fonts) — clean, modern, readable on mobile
- **Responsive:** Mobile-first, works on phones (primary use case for guests)
- **Vibe:** Warm, inviting, elegant — fitting for a family Passover gathering

## Files

```
passover-2026/
├── index.html          # Single page with embedded CSS/JS
├── docs/plans/         # This design doc
└── README.md           # Setup instructions (API key, embed URL, album link)
```

## Setup Steps (Manual, by Ben)

1. **Share calendars** with family members (edit access for those who should add events)
2. **Get calendar embed URL**: Google Calendar → Settings → calendar → "Integrate calendar" → iframe embed code
3. **Create shared Google Photos album** for the gathering, copy the share link
4. **Update `index.html`**: Paste embed URL and album link into the config section at the top of the file

## Repo

- **Name:** `bhorwitz-ahd/passover-2026`
- **Branch:** `main`
- **GitHub Pages:** Enabled, serving from `main` branch root
- **URL:** `https://bhorwitz-ahd.github.io/passover-2026/`
