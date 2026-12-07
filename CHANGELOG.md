# Changelog

thomasgrim.com / GRIM/OS. Versions follow semver from 1.3.0 on: **major** = redesign, **minor** = new features, **patch** = fixes.
Versions before 1.3.0 were assigned retroactively from the git history, so their grouping is approximate.

## 1.3.39 — 2026-12-06
- Top bar: `[9] vfx` opens the audio-reactive visualizer at vfx.thomasgrim.com (new tab).
- Grimamp eye (👁) next to the player clock now opens the same visualizer. Auto-visuals / idle screensaver is still available with `screensaver on|off`.

## 1.3.38 — 2026-11-16
- Spotify vanity URLs: `/menace`, `/get-out`, `/walking-green`, `/kids-at-play`, `/robots`, `/no-good`, `/radio-flows`, `/passing-high`, `/fall-changes`, `/hmph`, `/sofa-king-dirty`, `/96-strings`, and `/lift` redirect to the track on Spotify. `/music` and `/spotify` redirect to the tomGRIM artist page.

## 1.3.37 — 2026-11-05
- Brand tag `#grimbreaks` surfaces in grimfetch (`Tag:`), meta keywords / JSON-LD, `/etc/motd`, and `readme.txt` — Tom's ownable breaks micro-scene marker.

## 1.3.36 — 2026-11-05
- MIXES & SETS cover: Amber angled coffin ASCII art (Tom's mockup 3). Wordless `mixes-sets-{96,192,256,512}.png` for Android MediaSession cards; labeled `mixes-sets.jpg` + ID3 APIC on all 7 mix MP3s. `artFor()` cache-busts with `?v=SITE_VERSION`.

## 1.3.35 — 2026-11-05
- Photos: pin `IMG_0001` first, then `26 / 28 / 18 / 19` at the top of the gallery grid (remaining 28 keep relative order; still 33 unique).

## 1.3.34 — 2026-11-05
- Playlist order: `MIXES & SETS` now sits directly under `SINGLES` (before Soundtracks / Remixes / Phosphor Cache). Rank map: album → single → mix → soundtrack/remix → loops.

## 1.3.33 — 2026-11-05
- VU + Peak `SUB`: measure true 25–110 Hz energy from the FFT (no AGC × 2.8 redline). Groove sits ~`-10` to `-2` dB; only loudest sub drops kiss the clip lamp.
- 3D Terrain: ~3.5× slower `dt`-paced ridge scroll (~17 rows/sec, ~1.25s horizon), fixed inverted front scale, punchy transient relief + kick-reactive glow.

## 1.3.32 — 2026-11-05
- Grimamp VIZ: removed Radial Burst and Vectorscope — `VIZ` now cycles the 4 modes: `SPECTRUM · log`, `WATERFALL · log`, `VU + PEAK · L/R+SUB`, `3D TERRAIN · ridge` (0px `.vb-spec` layout shift). Stale `localStorage.grimViz` of `vector`/`radial` cleanly falls back to Spectrum.
- Theme colors on the 3 canvas visualizers across all 10 themes: Waterfall stores intensity history + 256-stop phosphor LUT (re-themes instantly); VU + Peak uses theme gradients / peak-hold / clip lamps (no hardcoded red); 3D Terrain gets CRT sky, occlusion fill, and depth-scaled multi-stop ridge strokes with front phosphor glow.
- `parseCssColor` replaces brittle 6-digit-only `hexRgb` — handles `#rgb`, `#rrggbb`, `rgb()`/`rgba()`, plus 1×1 canvas fallback; RGB cached in `refreshColors()`.

## 1.3.31 — 2026-11-05
- Phosphor Cache: Funky Breaks 3 (2025, 123 bpm) after Funky Breaks 2; Lonely Ghost (2023, 129 bpm) appended.
- Remixes: The Who - Eminence Front (tomGRIM RMX) (2011, 110 bpm).
- Singles: Haywire (2014, 137 bpm) — formerly Igneous Force of Impact.

## 1.3.30 — 2026-11-05
- MIXES & SETS: DJ iGNEOUS - Florida Breaks (2016) added as #3 (gain-only master from Drive `floridaforrob.mp3`; after Summer Promo 2010 and Open Format Set 2011).

## 1.3.29 — 2026-11-05
- Waveform: Option C recessed `<<` / `>>` rack paddles seek ±10s; Option B instructional header (`WAVEFORM · click to seek · << >> ±10s`); triple-tap seek removed — canvas is immediate click/drag position seek only.
- Top-bar jumps: scroll so each window title sits flush under `#topbar` (~5px clearance) with zero bleed from the panel above (no more double-counted overhang). Hash `scroll-margin` / `--jump-pad` matched. `ls -la ~/links` tab also re-jumps `#man` cleanly.
- Horizontal record scope (left): 24 dB/oct high-pass at ~42 Hz before the 2.5 kHz low-pass so kick/bass/mids punch without sub-bass heave crushing AGC.
- Grimamp VIZ switcher: cycle Spectrum · Waterfall · Vectorscope · VU+Peak · Radial Burst · 3D Terrain in the same `.vb-spec` footprint (0px layout shift); persists in localStorage; shell `viz` / `viz next`. Radial Burst draws on `#ring` around the record.

## 1.3.28 — 2026-11-05
- MIXES & SETS: DJ iGNEOUS - Summer Promo (2010) and DJ iGNEOUS - Open Format Set (2011) added as the 1st and 2nd sets (gain-only masters from Drive cuts; existing 01–04 paths kept).
- Waveform triple-tap fix: single-tap position seek waits ~300ms (cancelled by tap 2+), so a double/triple never jumps to x/width·duration on long mixes. Comfortable ~520ms tap window; exactly one ±10s per triple with ~500ms cooldown (no 4th/5th chaining); pointerdown+click no longer double-count. Drag-to-scrub unchanged.

## 1.3.27 — 2026-11-05
- Waveform: triple-tap (or triple-click) left half seeks −10s, right half +10s from the time before the tap sequence (keep tapping for ±20s, ±30s…). Single click/tap and drag-to-scrub unchanged; brief `« −10s` / `+10s »` flash on the waveform label.
- Spectrum label restored to `SPECTRUM · log` (log bass→treble bars unchanged).
- Horizontal scope around the record: left half tracks low+mid (lowpass ~2.5 kHz), right half tracks mid+high (highpass ~280 Hz), each with its own AGC so both sides stay lively.

## 1.3.26 — 2026-11-05
- Shuffle: Previous (#bprev / p / prev / MediaSession) walks back through played tracks instead of picking a new random one (restarts current if >3s in).
- Top-bar jumps scroll so each window's top border and title sit fully below the sticky header (dynamic offset for mobile wrap).
- Top-bar man jumps back to the man pages tab (no longer stuck on Links after visiting it).
- Grimamp is the 2nd item in the top menu bar ([2], key 2); section keys updated to match.
- DISPLAY menu: SMOKE: ON/OFF (persisted; also `smoke on|off` in the shell).
- Grim fetch label: Links: → External Links:.
- MIXES & SETS: rename DJ iGNEOUS - 90s Hip Hop (2017) → DJ iGNEOUS - '00 & '90s Hip Hop (2017) (aliases `90s-hip-hop` / `90s hip hop` kept).

## 1.3.25 — 2026-11-05
- Photos: 19 new framed shots (IMG_0015–IMG_0033), gallery is now 33 frames in a fixed mixed order (no shuffle on open). Added tools/add_photos.py for future adds with a near-duplicate check.
- DISPLAY menu: WRAP renamed to TERMINAL WRAP.

## 1.3.24 — 2026-11-05
- Maguntsche Ch. 1 / Ch. 2 replace the ASCII vinyl with a circular PS1-style Maguntsche demon face (theme glow + outline, slow rotate and bob). Driven by an optional per-track `disc` image field in tracks.json.
- Remixes: Gus Gus track retitled to Gus Gus - Believe (tomGRIM RMX) (display like other remixes; old name kept as alias).

## 1.3.23 — 2026-11-05
- Calmer visualizers: record spins a bit slower (time-based, not FPS-based), more analyser smoothing, slower spectrum peak falloff, and FX motion scaled by delta time. Spectrum stays log-scaled with bass on the left and treble on the right (label updated). Higher render detail from 1.3.21 kept.

## 1.3.22 — 2026-11-05
- Soundtracks: Maguntsche → Maguntsche Ch. 1 and Maguntsche (Four Corners) → Maguntsche Ch. 2, each with a "(game)" link to its Steam page (opens in a new tab; does not start playback).

## 1.3.21 — 2026-11-05
- Visualizers run sharper and smoother: up to 2× DPR, larger FFT (4096), denser spectrum/oscilloscope points, higher phone FPS (~55), and pause while the tab is hidden. The round and horizontal scopes now stroke with a themed gradient from the current theme colors.

## 1.3.20 — 2026-11-04
- Buffering indicator for long files: the waveform draws placeholder bars with a pulsing BUFFERING… in the theme accent, and the spectrum runs a slow scanning sweep while the stream (or the waveform) loads.
- Precomputed waveforms for the newest tracks and mixes (they were missing, so the browser downloaded the whole MP3 a second time just to draw them).

## 1.3.19 — 2026-11-04
- Terminal word wrap toggle: DISPLAY > WRAP: ON/OFF (off scrolls long lines sideways), saved between visits; also the wrap on|off shell command.

## 1.3.18 — 2026-11-04
- The player's album line now shows each track's own year (falls back to the album year).

## 1.3.17 — 2026-11-04
- 90s Hip Hop mix is now dated 2017 (title: DJ iGNEOUS - 90s Hip Hop (2017)); Face (ELEMENTS) is now 2006.
- Tracks by other artists (DJ iGNEOUS mixes, remixes) no longer get a "tomGRIM - " prefix in now playing, the player album line, shares or download names.
- Shorter privacy line under the BBS; full detail stays in the privacy command.

## 1.3.16 — 2026-11-04
- New on MIXES & SETS: DJ iGNEOUS - 90s Hip Hop (2007) and tomGRIM - Jerky Boy Beats (2017).
- New on ELEMENTS: Angles, Face and hmph. (2005), tracks 12–14.
- Shuffle now skips MIXES & SETS and PHOSPHOR CACHE entirely (by section, so future mixes are skipped too).

## 1.3.15 — 2026-11-04
- New on MIXES & SETS: DJ iGNEOUS - Set From Krocks Pub (2007).

## 1.3.14 — 2026-11-04
- New single: Trouble Girls (2018).

## 1.3.13 — 2026-11-04
- Cut Edge (ELEMENTS) is now dated 2006.

## 1.3.12 — 2026-11-04
- New on Remixes: **The Supremes - Where Did Our Love Go (tomGRIM RMX)** (2016).
- New on Soundtracks: **Another Scary Movie** (2018), a horror score.
- New on ELEMENTS: **Cut Edge**, a dj ign3ous-era cut.
- New on ELEMENTS: **Think About It** and **4** (2004), the oldest tracks on the site.
- New single: **Time Slows (Robs Song)** (2014).

## 1.3.11 — 2026-11-04
- New on Phosphor Cache: **Freestyle Test 01** and **Freestyle Test 02** (2025).

## 1.3.10 — 2026-11-04
- New on ELEMENTS: **String Theory** (2006), formerly the "96stringz" demo.

## 1.3.9 — 2026-11-04
- New version of **Alive** (Night Signals, 2023) replaces the old one.
- New on ELEMENTS: **Slow Burn** (2006), a dj ign3ous-era cut.
- New on Soundtracks: **Maguntsche (Four Corners)** (2019), the Four Corners theme from the Maguntsche series.
- Playing **Lost Together** switches to the NEON theme with drifting smoke; your own theme comes back when it ends or another track plays (same as Graveyard Over the Fire → FIRE).

## 1.3.8 — 2026-11-04
- New single: **Lost Together** (2024), with its own ASCII cover, in the Singles section.

## 1.3.7 — 2026-11-04
- /stats: "what changed" dialog since the last review, with highlighted changes and a clear-highlights button (saved across devices).
- /stats: line charts of total and daily visits since tracking began (humans vs bots).
- /stats: visitors grouped into named visitors (e.g. "Neon Fox 42"), known bots named (Googlebot, Bingbot…), city/region, browser/OS/device.
- /stats: Spotify card now uses the Spotify for Artists snapshot; the 6-hourly collector no longer writes blank Spotify rows.
- Privacy: anonymous analytics note in help and the feedback board.

## 1.3.6 — 2026-11-02
- SEO: clearer page title and description (tomGRIM / Tom Grim, downtempo, breakbeat, electro); name variants, genres and keywords added to the artist data; genres on each Spotify track.

## 1.3.5 — 2026-11-02
- SEO: artist profile now links Spotify, YouTube, TikTok and Instagram for search engines; the 8 Spotify tracks are listed as recordings; Spotify added to share metadata; sitemap refreshed.

## 1.3.4 — 2026-11-01
- Fix: the fullscreen icon next to weather now uses a pixel icon and follows the bar colours in every theme (it showed a pale box in some themes).

## 1.3.3 — 2026-11-01
- The theme picker is now a **THEME** dropdown styled exactly like **DISPLAY** (same box height, font, panel and keyboard controls). Both menus use all-uppercase labels.

## 1.3.2 — 2026-11-01
- Compact menu bar: one line on desktop, two on phones. New **DISPLAY** menu holds CRT, flicker, fullscreen and install app; a fullscreen icon sits next to weather; shorter theme box ("nightshift" is shown as "night").

## 1.3.1 — 2026-11-01
- Menu bar: FULLSCREEN and INSTALL moved to the left with icon + label; Spotify is now a "ᯤ SPOTIFY" text link (small uppercase), still last on the right. Clear tooltips and labels on all three.
- Titlebar, grimsh banner, uname/neofetch/motd/os-release and the /stats login now all show the real site version (v1.3.1) from one constant; the old month-based 6.x stamp is retired.

## 1.3.0 — 2026-11-01
- **Listen@Spotify** button on the now-playing line for tracks that are on Spotify (opens the song on Spotify with tomGRIM's artist page as the play context).
- Menu bar: pixel Spotify icon (artist page), **install** button (PWA install, or Add to Home Screen steps), **fullscreen** toggle ("best viewed in fullscreen, F11").
- **Background broadcast mode**: while the tab is hidden and music plays, the tab title becomes a scrolling "▶ now playing" ticker and the favicon shows a playing indicator; both restore when you come back.
- Media Session: title / artist / album / artwork and play, pause, next, previous, seek on lock screens and media keys.
- "Updated" line in sysinfo, driven by one version constant.
- grimfetch portrait fades to black at every edge and sits closer to the right border.
- This changelog (`changelog` command, link in sysinfo, CHANGELOG.md).
- IRC chat removed from the menu, links, help and man pages (code kept behind a flag for later).

## 1.2.2 — 2026-10-31
- Private /stats dashboard: privacy-safe visit logging, human vs bot classification, socials snapshots (YouTube, TikTok), passphrase login.
- Night Signals: Disappear and Eyes On You re-mastered from the source WAVs.

## 1.2.1 — 2026-10-27
- Man window with two pages (man tomgrim · ls -la ~/links); BBS takes over panel [4].
- Liked hearts are solid white; terminal echoes likes, BBS posts and new messages with quips.
- rm -rf / now holds the kernel panic, types a Hackers-quoted boot log and reboots back to the site, resuming the track.

## 1.2.0 — 2026-10-26 → 10-27
- BPM for every track (shown in the tracklist and ID3 tags); MIXES & SETS section.
- GRIMAMP: auto-visuals eye toggle (off by default), horizontal oscilloscope, title marquee, now-playing status line.
- Clickable theme swatches, clickable help and man cross-references, coloured man pages and status values, screensaver command.
- Installable app (PWA) and `install` command; Walking Green weather link (/weather).
- Likes (hearts + `like`) and the anonymous feedback BBS.
- "Ninety-Six Something" renamed to Passing High.
- Fixes: mobile keyboard covering the prompt, sticky hover fills on touch.

## 1.1.1 — 2026-10-25
- Performance: no layout shift on webfont swap, deferred scripts, optimised images, cheaper ring rendering on phones.
- Android and background playback fixes; never auto-starts audio.

## 1.1.0 — 2026-10-25
- GRIM/WX: 90s "local on the 8s" weather channel with live data, regional map, radar and satellite while Walking Green plays.
- Share links that cue a track and time (?t=&at=).
- grimfetch ASCII portrait; clickable fun commands in the motd.

## 1.0.0 — 2026-10-24 (launch)
- GRIM/OS retro terminal redesign: GRIMAMP ASCII player with spectrum, scope, waveform and FX knobs; themes and CRT filter; pixel-icon menu.
- Music library: Ember Hours, Night Signals, ELEMENTS, Phosphor Cache loops, singles, soundtracks, remixes; free downloads (`get`).
- grimsh terminal with a fake filesystem, system commands, ANSI colours and effects (fire, matrix, plasma and more), idle screensaver.
- Photo album, contact form, IRC chat, GoatCounter analytics, SEO / social cards, rm -rf / easter egg.
