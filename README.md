# Reclaim v26 — Science-Based Habit Freedom & Urge Surfing

**Reclaim** is a zero-cloud, offline-first Progressive Web App (PWA) for habit cessation, evidence-based urge surfing, and plain-language body and brain recovery tracking.

## What's Improved in v26
- **Fixed broken option rows:** A stray CSS block in v25 had lost its `.opt` selector (and swallowed `.opt:hover`), so every option row in Settings, Sound, Add Tracker, Slip and SOS modals rendered as an unstyled grey button. Restored the rule with proper padding, border, left-aligned text and a muted sub-label.
- **Scaling:** KPI values now scale with their cell width (container query units) instead of clipping with an ellipsis on 320px screens; Brain & Mood tile subtitles wrap to two lines instead of truncating.
- **Less clutter on mobile:** Recovery filter pills fit one row (the ‹ › buttons now show on 640px+ only, since swiping works on touch); dropped the repeated Recovery subtitle on phones; tighter banners, orb and card spacing; scroll rows get a right-edge fade; milestone banner stacks cleanly at 320px; shortened the "Daily Brain & Mood Habits" label (`reclaim-pwa-v26`).

## Previous Improvements (v25)
- **Video-Audited Mobile UI Fixes:** Converted Recovery filter pills, Journal reflection prompts, and Journal tag filters into horizontal scroll rows so narrow mobile viewports stay compact without multi-line pill clutter; prevented right-side `.opt` status labels from squishing against descriptions in Settings and Sound modals; refined 30-day heatmap cell height (`clamp(36px, 9.5vw, 46px)`) and spacing (`reclaim-pwa-v25`).

## Previous Improvements (v24)
- **Native-App UI Polish:** Added 4 interactive tap-mode indicator dots inside the central orb, subtle top drag-handle pills and GPU-composited slide-up animations on mobile bottom-sheet modals (pop-in on desktop), a right-edge scroll fade on the Body & Brain Recovery carousel, single-row horizontal scrolling for Headspace mood pills, dynamic weekday headers + a Today ring on the 30-day heatmap, and a lighter 3-icon mobile topbar (with Install remaining in Settings).
- **All-Device Responsive Scaling:** Added viewport-height-aware (`min(vw, dvh)`) sizing for the orb and SOS breathing circle (fixing landscape phones), fluid `clamp()` body typography and PIN keypad sizing for 320px–379px screens, safe-area horizontal insets, a `768px` tablet breakpoint for the 4-column KPI strip, and a `520px` max-width cap on the 30-day heatmap so calendar cells stay crisp on tablets and desktops (`reclaim-pwa-v24`).

## Previous Improvements (v23)
- **UI & Dark Mode Fixes:** Raised `#toast` above `#lockScreen` (`z-index: 220`) so incorrect PIN feedback is visible; added `color-scheme: light` / `dark` for native dropdowns, date pickers, and scrollbars; improved Dark Mode contrast on the 15-minute cooling pause button.
- **Modal & Mobile Layout Polish:** Added right clearance so the sticky modal close button (`×`) never overlaps titles or SOS controls; hid Taper fields in Edit Tracker unless Step-Down Taper is selected; locked background body scroll with `overscroll-behavior: contain` and `env(safe-area-inset-bottom)` padding on modals; made the PIN lock screen scrollable (`overflow-y: auto; justify-content: safe center`) on short/landscape viewports; removed double-wrapped `.ui-ico` spans on onboarding cards (`reclaim-pwa-v23`).

## Previous Improvements (v22)
- **2 New Science-Based Habit Categories (10 Habits, 219 Stages Total):** Added **Caffeine / Energy Drinks** (18 stages covering the 5–6h half-life, 24–48h headache peak, 7–9 day adenosine receptor reset, and deep-sleep gains) and **Nail Biting / Skin Picking** (16 dermatological and behavioral stages covering 24–72h inflammation drop, 1–2 week skin barrier repair, and 4–6 month full nail plate regrowth).
- **Targeted Biological Gaps Filled (+6 Stages):** Added **4 hours** (nicotine ~2h half-life) and **4 days** (>90% cotinine clearance) to Cigarettes and Vaping, **2 hours** (post-meal glucose/insulin baseline) to Sugar, and **15 years** (long-term upper aerodigestive cancer risk curve) to Alcohol.

## Previous Improvements (v21)
- **Expanded & Science-Verified Body & Brain Timelines (179 Stages Across 8 Habits):** Added 27 clinically grounded stages across all 8 habits (21–26 stages per habit), including platelet/HDL recovery for smoking, active clearance and 4-day/9-month stages for alcohol, 2025 mobile-detox RCT outcomes for screens, and 4-hour/4-day/11-week stages for cannabis and sugar.
- **Tighter Scientific Honesty:** Removed speculative brain-region labels from behavioral timelines (Porn, Doomscrolling, Custom Habit) and added explicit transparency notes on long-term vaping milestones where multi-year exclusive vaping data is still emerging.

## Previous Improvements (v20)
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
- `sw.js` — Offline-first Service Worker (`reclaim-pwa-v26`).
- `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — Vector and raster app icons.

## Privacy Architecture
100% of user data stays locally on your device inside `localStorage` (`reclaim:v1`) with zero cloud tracking or telemetry. Export and restore `.json` backups anytime from **Settings**.
