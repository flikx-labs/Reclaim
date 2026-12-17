# Reclaim v15 — Science-Based Habit Freedom & Urge Surfing

**Reclaim** is a zero-cloud, offline-first Progressive Web App (PWA) for habit cessation, evidence-based urge surfing, and plain-language body and brain recovery tracking.

## What's Improved in v15
- **Renamed & Streamlined Recovery Tab:** Renamed **Insights** to **Recovery** and stripped out 7 secondary blocks (peak window, time-of-day bars, VAS drop curve, cue extinction list, If–Then editor, temptation proofing checklist, savings goal, duplicate milestones, and recent logs), keeping the 4-stat KPI strip, 30-day heatmap, Body & Brain Recovery carousel, and tracker controls.

## Previous Improvements (v14)
- **Streamlined Brain Recovery Lab:** Removed the Daily Readiness Check and Calm-State Practice cards so the 365-day Illustrative Recovery Model expands cleanly across the tab.

## Previous Improvements (v13)
- **Responsive Across All Devices:** Rebuilt on a single unified stylesheet (replacing 7 stacked CSS override layers) with clean mobile, tablet, and desktop layouts and no portrait-only orientation lock.
- **Smooth, Jitter-Free Experience:** Removed the continuous 60fps background particle canvas, SVG blur repaint filters, forced layout reflows, and full-page re-renders on interactive clicks.
- **Strictly Evidence-Based:** Removed pseudoscientific audio presets (432 Hz, binaural theta/gamma) and overstated biological claims; replaced the fabricated Relapse Shield percentage with a transparent Daily Readiness Checklist; labeled the 365-day chart clearly as an illustrative recovery trend.
- **Plain-Language Science:** Renamed dense neuroscience jargon using `Simple Term (Scientific Term)` formatting throughout every tab, timeline, and SOS drill.
- **Deeply Researched Body & Brain Timelines (152 Stages Across 8 Habits):** Expanded every habit to 18–22 evidence-based milestones spanning minutes to multi-year recovery, written in plain language with scientific terms in parentheses.
- **Larger Animated Orb & Ambient Background:** Enlarged the central progress orb with a calm breathing halo, smooth orbital shimmer, progress-tip indicator, and GPU-composited drifting background light washes (zero JS canvas overhead).
- **Animated Bottom Tab Bar:** Added a zero-jitter, GPU-composited sliding active pill and spring icon micro-animation on tab switches (fully respecting `prefers-reduced-motion`).
- **Streamlined & Clutter-Free:** Consolidated SOS into 3 evidence-based modes (Breathe, Focus Reset, Reframe & Ground) and removed duplicate widgets.

## Package Contents
- `index.html` — Complete single-file application (zero external JS dependencies, backward-compatible with `reclaim:v1` local storage).
- `manifest.json` — Web App Manifest for Android, iOS, and Desktop installation.
- `sw.js` — Offline-first Service Worker (`reclaim-pwa-v15`).
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — Vector and raster app icons.

## Privacy Architecture
100% of user data stays locally on your device inside `localStorage` (`reclaim:v1`) with zero cloud tracking or telemetry. Export and restore `.json` backups anytime from **Settings**.
