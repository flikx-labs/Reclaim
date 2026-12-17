# Reclaim v20 — Science-Based Habit Freedom & Urge Surfing

**Reclaim** is a zero-cloud, offline-first Progressive Web App (PWA) for habit cessation, evidence-based urge surfing, and plain-language body and brain recovery tracking.

## What's Improved in v20
- **Security & Lock Hardening:** Blocked `keydown` and URL-hash shortcuts while PIN-locked, auto-closed open modals on background re-lock, and resumed pending hash shortcuts after unlock.
- **Data & UI Bug Fixes:** Prevented deleted trackers from stranding the Journal habit filter (and tightened habit-specific filtering), reset `seenMs` on Full Timer Reset and Taper → Full Stop so milestone banners re-trigger, fixed the 30-Day Clean tile readout for zero-cost habits, and synced onboarding habit icon badges on toggle.
- **Audio, Calendar & Offline Polish:** Fixed the 3-second noise loop crossfade seam, stabilized the daily `.ics` reminder `UID` to prevent duplicate events, and chained the Service Worker's offline navigation fallback (`reclaim-pwa-v20`).

## Previous Improvements (v19)
- **Streamlined 3-Tab Architecture:** Removed the standalone Brain Lab tab and folded a compact Savings & Time Projection card into Recovery; removed the arbitrary Scaled Timeline multiplier, the SOS "Urge Peaking Now" button, the Eye-Tracking Pacer sub-mode, the skewed Quick Resist (+1) button, and remaining orphaned state fields.
- **System Theme Support:** Replaced the stage-synced `sky` theme with standard **System / Light / Dark** (`prefers-color-scheme`) that updates live with OS settings.
- **Richer Insights & Personalization:** Tapping any day on the 30-day heatmap now displays logged triggers, VAS drops, and slip notes; added a 1-line Top Triggers & Peak Window summary in Recovery; added a Per-Trigger If–Then Plan editor in Edit Tracker.
- **Retention & Safety Tools:** Added a dismissible Milestone Celebration Banner with one-tap Share when new milestones unlock, a 14-day backup reminder badge in Settings, and a one-tap offline Daily 9 PM Calendar Reminder (`.ics`) download.

## Previous Improvements (v18)
- **Security & Data Safety:** Escaped single quotes (`&#39;`) and moved dynamic `onclick` values to `data-*` attributes; added confirmation before full data wipe; normalized imported JSON backups; surfaced `localStorage` save errors; excluded PIN from JSON exports; made background app `inert` while PIN-locked and re-locked after 60s backgrounded.
- **Accuracy & Consistency:** Fixed 30-day Clean Rate denominator for new trackers; subtracted logged Step-Down Taper units from avoided/saved stats and added On/Over target + Full Stop transition; preserved heatmap history across Full Timer Resets; fixed journal edit index drift on delete.
- **Accessibility, Audio & PWA Polish:** Added keyboard support to the daily pledge button and `inert` + `aria-labelledby` to modals; added SOS 0:00 completion cue and replaced idle 60fps loops in non-breathe modes; crossfaded generated background noise to remove loop clicks; added full-bleed maskable PNG icons and bumped Service Worker to `reclaim-pwa-v19`.

## Previous Improvements (v16)
- **Body & Brain Recovery First:** Moved the Body & Brain Recovery carousel to the top of the Recovery tab and auto-scrolled it directly to your current in-progress milestone on load.

## Previous Improvements (v15)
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
- `sw.js` — Offline-first Service Worker (`reclaim-pwa-v20`).
- `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — Vector and raster app icons.

## Privacy Architecture
100% of user data stays locally on your device inside `localStorage` (`reclaim:v1`) with zero cloud tracking or telemetry. Export and restore `.json` backups anytime from **Settings**.
