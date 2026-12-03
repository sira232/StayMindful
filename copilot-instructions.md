# Copilot Instructions — AUTO BAT\other\mindfulness

This subfolder is a **separate, unrelated side project** kept apart from the rest of the
`AUTO BAT` launcher collection, following the same `other\<project>\` pattern as
`other\timezync\`. Do not merge these notes into the root `.github/copilot-instructions.md`
or apply that file's conventions here (e.g. `%USERPROFILE%\<Name>.ps1` external scripts,
`RUN_ALL.bat` exclusion list) — they don't apply.

## What's here

- **Branding**: the app is displayed to the user as **"Stay Mindful"** (in `<title>`,
  `apple-mobile-web-app-title`, the `<h1>`, and `manifest.json`'s `name`/`short_name`) —
  renamed from the original "Mindful Moon" working name. The file name
  (`Mindful-Moon-Tracker.html`), folder name (`other\mindfulness\`), and internal
  identifiers (`localStorage` key `mindfulMoonLogs.v1`, service worker `CACHE_NAME` prefix
  `mindful-moon-tracker-v*`) were **intentionally left unchanged** so existing
  installs/shortcuts and stored data keep working — same "keep file name stable, only
  change visible branding" approach TimeZync uses. If asked to rename again, only touch the
  four visible-branding spots above plus this note, not the file/folder/storage names.
- **`Mindful-Moon-Tracker.html`** — mobile/browser PWA (no desktop `.hta` twin — mobile-only
  by design) for quick 5-emoji mood logging correlated with the Moon's Vedic position
  (Rashi/sign and Nakshatra+Pada) at the exact moment of logging.
  - **Mood buttons**: 8 fixed emojis — 😄 Great, 😊 Happy, 😐 Neutral, 😢 Sad, 😠 Angry,
    😒 Annoyed, 😤 Frustrated, 🥱 Tired (renamed from the original 5: "Good"→"Happy" and
    "Low"→"Sad", plus Annoyed/Frustrated/Tired added). Tapping one immediately logs an
    entry (no confirmation dialog — fast one-tap logging is
    the point) and shows a toast confirming what was recorded.
  - **"More" moods panel** (➕ More button at the end of the mood row, `#moreMoodsPanel`,
    reuses the `.settings-panel` open/close CSS pattern): a secondary grid of 21 extra
    `.mood-btn`s for less-common mental states — Calm, Grateful, Excited, Content, Relaxed,
    Loved, Motivated, Proud, Anxious, Stressed, Overwhelmed, Lonely, Insecure, Guilty, Numb,
    Irritated, Restless, Overstimulated, Confused, Nostalgic, Curious, Indifferent, Lazy. These
    share the same `logMood()`/`data-mood`/`data-emoji`/`data-label` markup as the main 8,
    so they're stored/displayed identically; tapping one also auto-closes the panel. The
    generic `.mood-btn` click-listener loop now skips any button lacking a `data-mood`
    attribute (used by the ➕ More toggle button itself, which only opens/closes the panel
    via its own dedicated listener and must never log a mood entry).
  - **Activity buttons** (separate row below mood buttons, "Daily check-ins" — renamed
    from "Log an activity" in v26/v27 since Hungry/Period aren't really "activities"): 🚶 Walk,
    🏋️ Exercise, 🧘 Meditation, 🤤 Hungry, 🩸 Period (period-cycle tracking; replaced an
    earlier 🍽️ Food option — removed since food logging wasn't being used, swapped
    1-for-1 for Period rather than adding a 6th button; v26 then swapped 😴 Sleep for
    🤤 Hungry, 1-for-1, same `data-mood`/row position). The 🩸 Period button is shown
    only when the user's gender setting (Settings → "Your Gender", `selGender`) is
    `female` — hidden entirely for `male` — via `applyGenderVisibility()`, which toggles
    `display:none` on the button and runs once at page load (inside `initSettingsPanel()`)
    plus again on every change of the dropdown. Gender is persisted in `localStorage`
    under `GENDER_KEY` (`mindfulMoonGender.v1`) via `loadGender()`/`saveGender()` and
    **defaults to `'female'`** so existing users who were already using Period keep
    seeing it until they explicitly switch to Male. These share the exact same
    `.mood-btn`
    markup/CSS and the same `logMood()` function as the mood row (just a different
    `data-mood`/`data-emoji`/`data-label`), so activities are stored, displayed in History,
    and shown with their Moon-sign/Asc house info identically to mood entries — there's no
    separate "activity" data model, just more emoji options feeding the same log.
  - **"Right now" panel** at the top shows the live Moon Rashi/Nakshatra/Pada (refreshed
    every 60s via `setInterval`) so the user has context before tapping, independent of any
    logging.
  - **Moon position engine**: the Moon/Sun/tithi/nakshatra everywhere except the Transit tab use a self-contained, dependency-free JS port of the published
    `mhah-panchang` npm package's lunar-longitude algorithm (Lahiri ayanamsa), embedded
    directly in the `<script>` block — **no backend, no API key, no network call, works
    fully offline**. It needs only the device's current date/time (via `new Date()`); no
    geolocation/location permission is requested or required, because the Moon's
    Rashi/Nakshatra at a given instant is a **geocentric** calculation — identical
    everywhere on Earth at that moment. Tithi (lunar day, see below) is likewise computed
    instantaneously/geocentrically from Moon-minus-Sun elongation, **not** via the
    traditional sunrise-anchored day-boundary method (true Panchang assigns one Tithi per
    calendar day based on what's current at the location's sunrise) — that would require
    a sunrise-time calculation this app intentionally does not implement, to stay
    consistent with the "live right now" design of Nakshatra/Rashi rather than a
    day-anchored Panchang.
    - Ported functions: `fix360`, `nutation`, `calcAyanamsaLahiri` (Lahiri ayanamsa formula),
    `moonTropicalLongitude` (full periodic-correction series — 93 + 27 term tables —
    faithfully copied from `mhah-panchang`'s `moon()` function), `sunTropicalLongitude` +
    `kepler` (ported from `mhah-panchang`'s `sun()`/`kepler()` — solar equation-of-center
    with periodic perturbation terms, used only for Tithi), `toJulianDay` (standard
    Meeus UT-based Julian Day, not the library's own `mdy2julian`/`dTime` deltaT path —
    the ΔT difference is only ~1 minute and irrelevant at nakshatra-width (13.33°)
    granularity).
    - **Validated** by installing `mhah-panchang` from npm in a scratch folder and comparing
    `MhahPanchang.calculate(date).Nakshatra`/`.Raasi`/`.Tithi`/`.Paksha` against this
    port's output for several dates (2026-01-01, 2026-05-15, 2026-10-05, 2027-12-31,
    2024-02-29 including a leap day, plus 2024-01-01/2024-06-15/2023-12-25 for Tithi) —
    all matched exactly (nakshatra name+index, pada, rashi name+index, paksha + tithi
    day-in-paksha + name).
    - Nakshatra index = `floor(siderealLongitude / (360/27))`; Pada = `floor((siderealLongitude
    mod nakshatraWidth) / (nakshatraWidth/4)) + 1`; Rashi index = `floor(siderealLongitude /
    30)`. Standard 27 Nakshatra and 12 Rashi (Mesha..Meena) name lists are hardcoded, not
    pulled from any external constant file.
    - **Tithi**: `getTithiInfo(moonTropicalLongitude, sunTropicalLongitude)` — elongation =
    `fix360(moon - sun)` (tropical longitudes directly; ayanamsa cancels out in the
    difference, so no sidereal conversion needed), `tithiNum = floor(elongation/12) + 1`
    (1-30). `tithiNum <= 15` → Shukla Paksha (waxing), day-in-paksha = `tithiNum`;
    otherwise → Krishna Paksha (waning), day-in-paksha = `tithiNum - 15`. Day 15 of each
    paksha is named Purnima (Shukla) / Amavasya (Krishna) instead of the standard 1-14
    name list (`TITHI_NAMES`: Pratipada, Dwitiya, Tritiya, Chaturthi, Panchami, Shashthi,
    Saptami, Ashtami, Navami, Dashami, Ekadashi, Dwadashi, Trayodashi, Chaturdashi).
    Displayed in the "right now" panel as a new line under the Nakshatra/Pada line, e.g.
    "Krishna Paksha, Dashami (Tithi 10)". Also stored on every logged mood/activity entry
    as a short code (`entry.tithiCode`, e.g. `S11` = Shukla Ekadashi, `K10` = Krishna
    Dashami — `S`/`K` + day-in-paksha number) and shown inline in the History one-liner.
    - **If this engine ever needs changing** (e.g. switching ayanamsa, adding Tithi/Yoga, or
      fixing a bug), re-validate the same way: `npm install mhah-panchang` in a scratch temp
      folder and diff results for several dates before trusting a change — do not just
      eyeball the ported formulas, they are dense periodic-term tables copied verbatim from
      the library and easy to transcribe incorrectly.
  - **Storage**: entries persist in `localStorage` under key `mindfulMoonLogs.v1` as a flat
    array of `{id, ts (ISO string), mood, emoji, rashi, rashiIndex, nakshatra,
    nakshatraIndex, pada, houseFromMoon, houseFromAsc}`. The last two are the house (1-12,
    via `houseFromReference()`) the logged Moon sign falls in from the user's saved Moon
    sign/Ascendant **at the moment of logging** (`null` if no chart was saved yet in
    Settings when that entry was logged) — captured per-entry rather than recomputed later,
    so history stays accurate even if the user's saved chart changes afterward. Scoped to
    one browser + origin/device only, same limitation as TimeZync's settings — no sync, no
    cloud backup. **Data safety (v29)**: every save calls `scheduleSafeguard()`, which mirrors
    all `SAFE_KEYS` into IndexedDB (`mindfulMoonSafe`/`kv`/`snapshot`) and calls
    `navigator.storage.persist()`. On startup, if `localStorage` has no logs/notes but the
    IndexedDB mirror does, it is restored automatically and the page reloads. Settings →
    "Backup & Restore" has **Save backup to phone** (downloads
    `stay-mindful-backup-<date>.json` via `Blob`/`<a download>` to Android Downloads, which
    survives "Clear site data"), **Share** (Web Share API with file, shown only if supported),
    and **Restore from backup** (accepts the new format or the legacy plain logs array; asks
    before replacing existing data). A banner prompts for a backup when none was saved in 7
        days (snooze 1 day); in addition, the first tap anywhere after 3 days (`AUTO_BACKUP_DAYS`)
        triggers `saveBackupFile()` automatically (downloads need a user gesture on Android). Never rename storage keys or the origin/URL — a new origin loses all
    data. New persisted keys must be added to `SAFE_KEYS`.
  - **Moon Guide (bottom of the page, `renderMoonGuide()`)**: the interpretation lives here,
    not in the top "right now" panel (which only shows "From Moon sign - Nth house" /
    "From Asc - Nth house"). Tables: `SIGN_TONE`, `SIGN_GOOD`, `SIGN_WATCH`, `MOON_DIGNITY`
    (strong Vrishabha/Karka, comfortable Mithuna/Simha/Kanya, strained Vrischika, neutral
    rest), `NAK_TONE` (27 nakshatras), `HOUSE_FROM_ASC` ({area, good, watch}),
    `HOUSE_FROM_MOON` (mood keywords; favorable houses 1,3,6,7,10,11 = Chandra Gochar).
    Overall outlook = house favorability (±1) + dignity (strong +1, strained −1). Shows
    sign/nakshatra box, Moon-sign view, Ascendant view, overall chip, plus collapsible
    all-12-houses and all-12-signs tables with today's rows highlighted. Re-renders only when
    the `guideSig` (sign|nakshatra|chart) changes so open `<details>` stay open. General
    awareness cues, not predictions. **Tithi & Moon strength box is first in the guide**:
    `moonStrengthPct()` (linear estimate: Shukla day/15, Krishna (15−day)/15, so Purnima
    100%, Amavasya 0%; not a classical figure), `TITHI_TYPES` (Nanda/Bhadra/Jaya/Rikta/Purna
    repeating every 5 tithis, standard Muhurta tradition, not BPHS verbatim), a phase note,
    and the strength feeds `overallInfo()` (≥75% +1, ≤25% −1). `guideSig` includes
    paksha+day. **Accuracy basis:** Moon sign cross-checked against
    `astronomy-engine` + Lahiri ayanamsa (1999/2000 random samples agree; the one miss was
    within 0.05° of a sign boundary). BPHS/classical-backed: whole-sign houses from natal
    Moon, favorable houses 1,3,6,7,10,11, classical Moon results per house (wealth/disease/
    fear etc., reflected in `HOUSE_FROM_MOON`), Moon dignity (exalted Vrishabha, own Karka,
    debilitated Vrischika, friendly Mithuna/Simha/Kanya via Mercury/Sun lords), and a
    waning-Moon (Krishna Paksha) weakness note (`guideSig` also includes paksha). **Not**
    literal BPHS (own interpretation): the from-Ascendant reading (standard bhava
    significations), all "Good for/Watch" wording, sign tones, nakshatra keywords, and the
    Overall score. Not implemented: none pending here (Vedha added in v42, Tarabala in v39),
    exact-degree exaltation/moolatrikona.
  - **History list** (below the week grid, `renderHistory()`): shows only the **currently
    selected day**'s logged moods (newest first) — not a dump of all history. Section title
    is just the date label itself (`formatDateHeader()`, e.g. "Today"/"Yesterday"/full date —
    no "History —" prefix). Defaults to **today** on page load. Each row is a compact
    one-liner: a `.time` line (`formatTime()`) followed by a single `.moon-info` line in the
    form `<emoji> <Mood> — Moon in <Rashi>, <Nakshatra> P<pada>[, <TithiCode>][, Moon(NH), Asc(NH)]`
    — e.g. "😊 Happy — Moon in Karka, Pushya P4, K10, Moon(6H), Asc(4H)". The mood label is
    derived via `capitalize(entry.mood)` (the stored slug, e.g. "happy"); `<Rashi>` is shown
    as just the short Sanskrit name (`rashiShort()` strips the "(English)" translation that
    `RASHI_NAMES`/`entry.rashi` otherwise carries, e.g. "Karka (Cancer)" -> "Karka" — applied
    at render time in the "right now" panel, History, and the log toast too, so it also
    applies retroactively to older stored entries without needing a data migration; the
    full "Sanskrit (English)" form is still used in the chart-sign dropdown where English
    helps with picking a sign). Nakshatra keeps its
    plain English/Sanskrit name as-is (e.g. "Pushya"), only Pada is shortened to `P<n>` instead
    of "(Pada n)". `TithiCode` is a short form (`S`/`K` for Shukla/Krishna Paksha + the 1-15 day
    number within that paksha, e.g. `S11` = Shukla Ekadashi, `K10` = Krishna Dashami) stored on
    the entry at log time (`entry.tithiCode`); omitted for entries logged before this feature
    existed. The `Moon(NH), Asc(NH)` suffix is appended only when both house fields are
    present on that entry (omitted for entries logged before a chart was saved). A
    per-entry delete (✕) button sits at the row's end.
    There is **no "Clear All" button** (removed on purpose — user didn't want an easy way to
    accidentally
    wipe everything; per-entry ✕ is the only deletion path).
  - **Weekly view** (`renderWeekView()`, between the mood buttons and History): a 7-column
    grid always starting **Sunday** (`DAY_LABELS = ['Sun','Mon',...,'Sat']`), one column per
    day of the selected week, each showing just that day's label and date number (no
    per-day emoji list anymore — that's now only shown below in the selected day's History
    section to avoid duplicating the same info in two places). `weekOffset` (0 = week containing today, negative = past, positive = future)
    drives `getWeekStart()`; Prev/Next buttons both work in either direction — **this app is
    diary-style, so future weeks are intentionally navigable** (unlike a strict mood-only
    tracker) so the user can write a Journal note (see below) ahead of time. Today's column
    is highlighted via `.is-today`; **clicking any day column** sets module-level
    `selectedHistoryDate` to that day and re-renders both `renderHistory()` and
    `renderJournal()` so History + Journal below always reflect the clicked day
    (`.is-selected` class marks it). Logging a new mood (`logMood()`) resets
    `selectedHistoryDate`/`weekOffset` back to today so the fresh entry is immediately
    visible. Re-rendered after every log/delete alongside `renderHistory()` — keep both
    calls in sync if either data-mutating action changes.
  - **Journal notes** (section below History, titled plain **"Notes"** — no date suffix,
    since it's implicitly tied to the same selected day as History right above it,
    `renderJournal()`/`NOTES_KEY`): one free-text
    note per calendar day, always shown for the same `selectedHistoryDate` as the History
    section above it (so clicking a different week-grid day updates both together).
    Persisted in `localStorage` key `mindfulMoonNotes.v1` as a flat `{ "<Date#toDateString()
    key>": "note text" }` map (saving an empty/whitespace-only note deletes that day's
    key instead of storing blank text). Saved explicitly via a **"Save Note"** button (not
    autosave-on-type) — simple one-way save, no debounce/dirty-tracking. Since future weeks
    are navigable, notes can be written for future dates too (diary/planning use), even
    though mood-emoji logging itself only ever logs "right now" (there's no corresponding
    "log a past/future mood" input — only notes support backdating/future-dating).
  - **House-position lines** (bottom of the purple "right now" panel, `renderHouseLines()`):
    a one-time settings input (⚙️ button in the header, opens `#settingsPanel`) lets the
    user pick their own **Moon Sign (Rashi)** and **Ascendant (Lagna)** from the same 12
    `RASHI_NAMES`; saved to `localStorage` key `mindfulMoonUserChart.v1` as
    `{moonSignIndex, ascSignIndex}` (0-11, Aries=0). Once set, the panel shows 2 lines:
    which house (1-12) the currently-transiting Moon sign falls in counted from the user's
    Moon sign, and separately from their Ascendant — standard North-Indian-diamond-kundli
    **whole-sign house counting**: `house = ((currentMoonSignIndex - referenceSignIndex + 12)
    % 12) + 1` (`houseFromReference()`), i.e. the reference sign itself is always the 1st
    house and houses count forward through the zodiac. Displayed as 2 short lines, e.g.
    "From Moon sign - 1st house" / "From Asc - 10th house" (verified against a Moon sign
    Virgo + Ascendant Sagittarius + transiting Moon in Virgo example). If no chart is saved yet, shows a hint
    pointing at the ⚙️ Settings button instead. Recomputed every `updateNowPanel()` tick
    (60s) and immediately after Save.
  - **Tarabala (v39)**: optional **birth nakshatra** for you (`selNak`) and the partner
    (`selPartnerNak`), stored as `nakshatraIndex` (0-26 or null) inside `mindfulMoonUserChart.v1`
    / `mindfulMoonPartner.v1`; the dropdown lists only nakshatras overlapping the chosen Moon
    sign (`nakshatrasInSign()`, `fillNakSelect()`). `taraInfo(birthNak, transitNak)`: count
    from birth star to the transiting Moon's star, `tara = ((count-1) % 9) + 1`, names/tones in
    `TARA` (favorable 2 Sampat, 4 Kshema, 6 Sadhana, 8 Mitra, 9 Parama Mitra; careful 1 Janma,
    3 Vipat, 5 Pratyak, 7 Naidhana). Shown as a Tarabala box in You/Partner tabs and a line per
    person in Together; hidden when no nakshatra is set. It is informational and does **not**
    change the Overall score. Standard Muhurta/Jyotish tradition rather than BPHS verbatim.
  - **Transit tab (v41, app 2.2.0)**: sixth bottom tab (`#tab-transit`, `renderTransit()`).
    Shows a North Indian diamond rashi chart (SVG, `trSvg()`, house anchors in `TR_HOUSE`; Lagna
    in the top diamond, anticlockwise) plus a table of Lagna + 9 grahas (Sun, Moon, Mars,
    Mercury, Jupiter, Venus, Saturn, Rahu, Ketu): degree°′″ (truncated), sign, nakshatra-pada,
    retrograde flag, and the next pada/nakshatra change and next sign change (`trNextChanges()`:
    coarse forward scan + bisection to ~0.5 s; retrograde ingress marked ↩). Date/time picker
    with ◀ ▶ (±1 day) and Now; live view refreshes every 30 s. Engine section `TRANSIT ENGINE`
    in the main script: positions from the **bundled astronomy-engine 2.1.19** (MIT, inlined as
    its own `<script>` near the top; keep its license header) — `GeoVector` (aberration on) →
    `Rotation_EQJ_ECT` → minus `nutation()` minus `trAyanamsa()` (mean Lahiri, fitted to Swiss
    Ephemeris: `TR_AYAN_J2000 = 23.85735` + general precession). **Rahu/Ketu = MEAN node**
    (Drik Panchang's default; no true-node toggle yet). Lagna = `trLagnaLon()` from GMST,
    equation of equinoxes, true obliquity and the location in Settings. Verified against Swiss
    Ephemeris (`sweph` npm, Moshier, Lahiri) over 8 dates: planets ≤ ~11″ (Venus/Saturn worst),
    Rahu < 1″, Lagna ≤ ~1.5″. A third-party page quoting Drik's Rahu→Makara time (5 Dec 2026
    19:28 IST) disagreed with Swiss Ephemeris and this engine (≈22:30 IST) by ~3 h; Drik itself
    could not be fetched, so that was not chased. Times use the device time zone.
  - **Gochara & Vedha (v42, app 2.3.0)**: card at the bottom of the Transit tab
    (`renderVedha(rows)`, tables `VEDHA`, `VEDHA_THEME`, `vedhaExempt`). Counts Sun, Moon, Mars,
    Mercury, Jupiter, Venus, Saturn from the saved natal Moon sign; favorable houses map to a
    Vedha (obstruction) house per BPHS ch. 65-66; a favorable planet is "blocked" when another
    planet occupies its Vedha house. Sun-Saturn and Moon-Mercury are exempt; Rahu/Ketu are not
    in the classical table. Each planet shows a one-line meaning. The Transit tab was also
    restyled (hero date bar, cards, coloured planet badges via `TR_COLOR`/`trBadge`, tinted kendra
    houses). Prompts for a Moon sign if none is saved. Vedha is no longer a backlog item.
  - **LUXE DAY theme (v48, app 2.8.0) is the CURRENT look and supersedes the dark Cosmic Night/Royal Luxe notes below**: the dark CSS blocks were deleted; the last CSS block ("LUXE DAY") sets an ivory/champagne-gold palette (CSS vars `--gold*`, `--hair`, `--serif`), serif display headings, deep-aubergine hero panels (`.now-panel`, `.mh-hero`, `.tr-hero`, `.g-profile`) and hides explanatory notes (`.guide .g-note`, Transit/Muhurta `.settings-hint`, `.mh-use`). Needed messages use `.mh-need`. JS colours (`trSvg`, `TR_COLOR`, `SENTIMENT_COLOR`, theme-color/manifest `#f7f1e3`) are light-theme values. Keep new copy minimal.`r`n  - **Muhurta tab, graha lords, Cosmic Night theme (v45–v46, app 2.6.0–2.7.0)**: now 7 tabs; the 🕉️
    Muhurta tab (`#tab-muhurta`, `renderMuhurta`, `mhSunTimes`, `mhSlots`, `mhMoonSegments`) shows
    sunrise/sunset-based Hora (12 day + 12 night), Choghadiya, Rahu Kaal/Yamaganda/Gulika/Abhijit and
    Moon nakshatra/sign windows scored with Tarabala/Chandrabala; date nav, 30 s refresh, times in the
    location's IANA zone. Panchang card rows (`pgRow`) add graha lords for tithi/yoga/karana
    (`TITHI_GRAHA_CYCLE`, `YOGA_GRAHA_CYCLE`, `KARANA_GRAHA`; traditional, sources vary). v46 is a dark
    theme: the last CSS block ("COSMIC NIGHT THEME") overrides earlier light styles (starfield, glass
    cards, glass nav); new light-coloured widgets must be styled there. Home has a live moon-phase orb
    (`moonOrbSvg`). v47 adds a final "ROYAL LUXE" CSS block (champagne-gold borders/titles, Georgia serif headings, gold nav indicator; Muhurta/Transit heroes forced dark with !important because an earlier rule turned them white) and moves the compact `.mh-mrow` Moon Tara/Chandra card (via `<!--MOON-->` placeholder) directly under "Right now". `trSvg`, `TR_COLOR`, `SENTIMENT_COLOR` and manifest/theme-color use dark-friendly colours.
  - **Birth-details calculator + names (v44, app 2.5.0)**: Settings has a `birth-box` (per person:
    `initBirthBox` in `initSettingsPanel`, ids `bbYou`/`bbPartner`) that takes date/time/place, geocodes
    via Open-Meteo (`geocodePlaces`, ranks by extra comma tokens, picker if several), converts local→UTC
    with the geocoder's IANA zone (`localToUtc`, 2-pass DST; historical LMT quirks ignored) and uses the
    Transit engine (`trSiderealLon('Moon')`, `trLagnaLon`, `trDescribe`) in `computeBirthChart` to fill the
    Moon/nakshatra/Asc selects. Unknown time → noon Moon, no Asc, warning if Moon changed sign that day.
    Stored in `BIRTH_KEY='mindfulMoonBirth.v1'` (in `SAFE_KEYS`, so backed up). User name is `chart.name`
    (≤20 chars, optional, `#inpUserName`; partner name `#inpPartnerName`, asked above its birth box);
    names appear in Guide tab labels, a `.g-profile` "Guide for" card in `personBoxes`, `togetherBox` and
    `taraLine`. Always `escHtml` names; old charts without `name` fall back to "You". Settings also has a
    `.privacy-box` 🔒 note (all data stays on the phone, developer has no access; only place-name lookups
    leave the device) — keep it accurate if network calls change.
  - **Panchang lords & validity (v43, app 2.4.0)**: the Guide's "Panchang at a glance" box shows the
    presiding lord (deity) of tithi/yoga/karana (`TITHI_LORDS`, `YOGA_LORDS`, `KARANA_LORDS`,
    `tithiLord()`) and, via `panchangSpans(date)` + `spanText()`, the start → end time of the running
    Moon sign, nakshatra, tithi, yoga and karana (15-min outward scan, then ~1 s bisection; blocks use
    `.g-valid`). `getMoonPanchang()` now uses the Transit engine (`trSiderealLon` for Sun/Moon) when
    astronomy-engine is loaded, falling back to the old mhah-style Moon/Sun series otherwise, so
    tithi/yoga/karana boundaries are arcsecond-accurate and consistent everywhere. Also a shared UI
    polish layer (gradient page titles, white cards with shadow, active-tab indicator, selected-day
    lift) — see the "shared polish across tabs" CSS block. README.md was rewritten to describe all six tabs.
    Other open ideas: Capacitor/Play Store wrapper, generic default location (privacy item).
  - **Bottom-tab navigation (v38; Transit added in v41)**: the single long page is now 6 `.tab-page` sections
    switched by a fixed `#bottomNav` and `showTab(name)`: **Home** (`#tab-home`: now panel with
    "↩ Back to today" `#btnBackToday`, mood rows, daily check-ins), **Journal** (`#tab-journal`:
    week grid, history, notes), **Guide** (`#tab-guide`: Moon Guide), **Transit** (`#tab-transit`,
    see the Transit bullet above), **Insights**
    (`#tab-insights`, rendered on show), **Settings** (`#tab-settings`, split into Location /
    Your chart / Partner cards, a Save bar, Backup & Restore and About; `updateSafeStatus()` runs
    on show). There is no longer a ⚙️ header button or `#settingsPanel`/`.open` toggle; Save
    returns to Home, and a heatmap day click jumps to Journal. All element IDs were kept so
    existing logic is unchanged; new pages must be direct children of `.card`.
 `updateNowPanel()` uses `getViewMoment()`, so tapping a day
    in the week grid (or the calendar heatmap) updates both the top panel and the Moon Guide.
    Today = live current time; any other day = local-noon preview (labelled "preview"). A
    "Changes this day" guide box lists Moon sign / nakshatra / tithi change times from
    `moonEventsForDay()` (10-min scan + bisection, ~1 min accuracy; the top panel shows the
    day's sign ingress in `#nowChange`). Week navigation has no limit in either direction.
    `guideSig` includes the viewed day.
  - **Partner (optional, v37)**: ⚙️ Settings → "Partner (optional)" (`chkPartner`, name,
    `selPartnerMoon`, `selPartnerAsc`) saves `mindfulMoonPartner.v1`
    `{name, moonSignIndex, ascSignIndex}` (in `SAFE_KEYS`, so backed up/restored; unticking
    removes it). Single users see no change. With a partner: the top panel adds a partner
    line, and the Moon Guide gets You | Partner | Together tabs (`guideTab`, tab clicks
    delegated on `#guideBody`; `guideSig` includes partner + tab). `personBoxes()` renders
    either person; `togetherBox()` shows both houses side by side, a combined verdict
    (both favorable / both challenging / one needs patience), each Ascendant area, and the
    natal Moon-sign relation via `MOON_PAIR` (1/7, 3/11, 4/10 harmonious; 2/12, 5/9, 6/8
    "needs care" per bhakoot; sign-only, not full Ashta-koota). Partner name is user text,
    so always pass it through `escHtml()`.
  - **Location setting** (same ⚙️ Settings panel, above the chart fields): a plain text
    input (`#inpLocation`, e.g. "Toronto, Hamilton, ON, Canada") that's geocoded on Save
    via the free **Open-Meteo Geocoding API** (`geocoding-api.open-meteo.com/v1/search`, no
    key required) in `geocodeLocation()`, returning `{name, lat, lon, timezone}`. Saved to
    `localStorage` key `mindfulMoonUserLocation.v1`; `getActiveLocation()` returns this or
    falls back to `DEFAULT_LOCATION` (Toronto, Hamilton, ON ≈ 43.1727, -79.9358,
    `America/Toronto`) if nothing is saved yet. On successful geocode the weather cache is
    cleared and re-fetched immediately; on failure a `.settings-hint.error` message is shown
    and the previous location is kept. **Important — this location only drives weather and
    the displayed "local time" string, not the Moon Rashi/Nakshatra itself**: the Moon
    engine is geocentric (same sign/nakshatra everywhere on Earth at a given instant — see
    the Moon-engine bullet above), so changing location never changes Panchang values, only
    which city's weather/clock is shown alongside them. If this expectation ever changes
    (e.g. a future sunrise-based Tithi feature needing true observer location), revisit this
    note.
  - **Weather badge** (top-right of the header, `updateWeather()`): shows one of 5 simple
    conditions — Sunny, Partly Sunny, Cloudy, Rain, Snow (with matching emoji) — fetched
    from the free **Open-Meteo** `current_weather` API (`api.open-meteo.com/v1/forecast`,
    no API key/signup required, CORS-friendly for client-side `fetch`), using the user's
    saved location (`getActiveLocation()`, see above) instead of a hardcoded coordinate.
    Open-Meteo's numeric `weathercode` is mapped in `weatherCodeToDisplay()` down to
    just those 5 buckets (e.g. codes 0/1→Sunny, 2→Partly Sunny, 3/45/48→Cloudy,
    51-67/80-82/95-99→Rain, 71-86→Snow). Result is cached in `localStorage` under
    `mindfulMoonWeatherCache.v1` with a 20-minute TTL (`WEATHER_TTL_MS`) to avoid refetching
    on every reopen within that window, and falls back to the last cached reading (or a
    neutral `—` placeholder) if the fetch fails (e.g. offline). Runs once on page load
    alongside `updateNowPanel()` — it does not auto-refresh on a timer like the Moon panel,
    since weather conditions here only need to update when the app is (re)opened (also
    re-triggered immediately after a location change is saved). Both `updateNowPanel()` and
    `updateWeather()` are also re-triggered immediately on a `visibilitychange` event when
    the document becomes visible again (e.g. user switches back to the app after it was
    backgrounded) — needed because Android/browsers pause JS timers (including the 60s
    Moon-panel interval) while the app is hidden, so without this the panel/weather could
    otherwise show stale data until the next timer tick after reopening. No manual refresh
    button was added since this visibility-based auto-refresh covers reopening already.
  - **Insights** (bottom of the ⚙️ Settings panel, `renderInsights()` — recomputed every
    time Settings is opened, read-only/no persistence of its own, purely derived from
    existing logs): activities (Walk/Exercise/Meditation/Sleep/Period) are excluded from all
    of these via `isMoodEntry()`/`MOOD_SENTIMENT` lookup, since they're actions not
    feelings — only the 30 actual mood buttons (8 main + 22 "More") count.
    - **This week's mood breakdown** (`renderWeekInsight()`/`computeWeekMoodStats()`): a
      dominant-mood badge ("Most common this week: 😊 Happy (x5)") plus a bar-chart list of
      every mood logged in the **current real calendar week** (`getWeekStart(0)` — always
      "this week", independent of whatever week the user has navigated the week-grid to).
    - **Streaks** (`renderStreaksBlock()`/`computeStreaks()`): an overall "🔥 N-day logging
      streak" (counts consecutive days with any entry, mood or activity, walking backward
      from today — gives a 1-day grace if today hasn't been logged yet so the streak
      doesn't look broken before the user has a chance to log) plus the single longest
      current per-mood/activity streak (e.g. "3-day Meditation streak") if ≥2 days.
    - **Mood calendar heatmap** (`renderInsightCalendar()`, its own `insightMonthOffset`
      state + Prev/Next month nav, independent of the main week-grid's `weekOffset`): a
      Sun-start month grid where each day cell is colored by that day's **dominant
      sentiment bucket** — positive/neutral/negative (`MOOD_SENTIMENT` maps every mood
      word to one of these 3 buckets; `SENTIMENT_COLOR` gives each a pastel green/gray/red)
      rather than one color per exact mood (29 distinct colors would be unreadable); hover
      title shows the exact top mood+count for that day. **Clicking a day cell** jumps the
      main week-grid/History/Journal to that day (computes `weekOffset` via
      `getWeekStartForDate()` vs. `getWeekStart(0)`) and closes the Settings panel, same
      end result as clicking a day in the main week grid.
    - **Mood patterns by house** (`renderHousePatterns()`/`computeHousePatterns()`): groups
      logged entries — filtered to the selected **Patterns range** (see below) — by
      `houseFromMoon` and separately `houseFromAsc` (the per-entry
      snapshot fields — see Storage above), and for each house (1-12) that has at least
      `MIN_HOUSE_ENTRIES` (3) logged entries within range, shows the single most frequent
      mood for that house, e.g. "6th house — mostly 😊 Happy (4/6)". Houses below the
      threshold are
      silently omitted (not shown as "not enough data") to keep the list focused on
      patterns with at least minimal statistical weight; if literally no house has enough
      data yet, a single hint line explains the 3-entries-per-house requirement instead.
      Collapsed by default (see collapsible-blocks note below) since this list naturally
      caps at 24 rows (12 houses × Moon/Asc) and can get long with a year+ of data.
    - **Mood patterns by Tithi** (`renderTithiPatterns()`/`computeTithiPatterns()`): same
      shape/threshold/range-filter logic as the house patterns above, but grouped by the
      per-entry
      `tithiCode` snapshot (see Storage/Tithi notes above) instead of house — e.g. "Krishna
      Dashami (K10) — mostly 😢 Sad (3/4)". Sorted Shukla-before-Krishna, then ascending
      day-in-paksha within each. Entries logged before the Tithi feature existed (no
      `tithiCode`) are simply excluded from this grouping, same omission pattern as the
      house-pattern threshold.
    - **Collapsible blocks + Patterns range** (anti-clutter for the two blocks above, since
      they're the only ones that grow with total logging history — everything else in
      Insights is inherently bounded: weekly stats reset weekly, the calendar is one month
      at a time with its own nav). A `#selInsightRange` dropdown directly under the
      "Insights" title (`Last 30 days` / `Last 3 months` (default) / `Last 6 months` /
      `Last 12 months` / `All time`) filters which logged entries feed
      `computeHousePatterns()`/`computeTithiPatterns()` only — persisted in `localStorage`
      under `mindfulMoonInsightRange.v1` via `loadInsightRangeDays()`/
      `saveInsightRangeDays()`/`filterLogsByInsightRange()`. Separately, the "Mood patterns
      by house" and "Mood patterns by Tithi" block bodies are wrapped in a collapsible
      `.insight-body` (collapsed by default, toggled by clicking the `.insight-subtitle.
      toggle` header with its `▾` caret — wired generically in `initSettingsPanel()` via
      `data-toggle="<bodyElementId>"`, not special-cased per block) so a year+ of
      accumulated patterns doesn't dominate the Settings panel by default; the other
      Insights blocks (week breakdown, streaks, calendar) stay always-expanded since they
      never get long.
- **PWA wrapper** — same pattern as `other\timezync\IST-Meeting-to-Calendar.html`:
  - **`manifest.json`** — `name`/`short_name: "Stay Mindful"`/`"StayMindful"`, `start_url:
    "./Mindful-Moon-Tracker.html"`, `display: standalone`, purple theme
    (`background_color: #ede6fb`, `theme_color: #5b3a9e`).
  - **`icons/icon-192.png`, `icons/icon-512.png`, `icons/icon-maskable-512.png`** —
    generated once via a PowerShell + `System.Drawing` script (not saved as a repo file,
    same as TimeZync's icons) — a purple-gradient circle with a cream crescent moon and a
    yellow smiley face overlapping it. Regenerate the same way if the icon design changes.
  - **`service-worker.js`** — minimal cache-first service worker, same shape as TimeZync's.
    `CACHE_NAME` is currently `mindful-moon-tracker-v60` (v48 = app 2.8.0: Luxe Day theme replaces the dark themes; v47 = app 2.7.1: Royal Luxe gold/navy skin, compact Tara/Chandra card under "Right now"; v46 = app 2.7.0: Cosmic Night dark theme + moon orb; v45 = app 2.6.0: Muhurta tab + graha lords; v44 = app 2.5.0: birth-details calculator, names, privacy note; v43 = app 2.4.0: Panchang lords + validity times, UI polish; v42 = app 2.3.0: Gochara & Vedha + Transit restyle; v41 = app 2.2.0: Transit tab with bundled astronomy-engine; v40 = app 2.1.0: Panchang-at-a-glance box with yoga/karana/lords/deity/navamsa, Chandrashtama alert, next-signs lookahead, 6 more moods on the main row with the rest behind ➕; v39: Tarabala; v38: bottom-tab navigation, see above;     v37: optional partner and Together tab;
    **VERSIONING (required on every release):** in `Mindful-Moon-Tracker.html` bump `APP_VERSION` (semver) and
    `APP_BUILD` (must equal the `CACHE_NAME` number) and add a line at the top of `APP_CHANGELOG`; they render at the
    bottom of the Settings tab ("Version x.y.z (build N)" + "What's new").
    v36: Moon panel/guide follow the selected day; see the bullets above)
    (v29-v35: data-safety/backup
    features, Moon Guide at the bottom, BPHS-aligned Moon-house wording and the waning-Moon
    (Krishna Paksha) note — see the Storage and Moon Guide bullets above) (changelog since v18: v19 added the
    Tithi (lunar day) feature — `sunTropicalLongitude`/`kepler` ported from
    `mhah-panchang`'s `sun()`, Shukla/Krishna Paksha + day-in-paksha + name shown as a new
    line under Nakshatra in the "right now" panel, plus a short `tithiCode` (e.g. `S11`/
    `K10`) stored per log entry and shown inline in History rows; v20 added a "Mood
    patterns by Tithi" Insights block (same shape as the house-pattern block, grouped by
    `tithiCode`) and a `visibilitychange`-triggered refresh of the Moon panel + weather so
    reopening the backgrounded app always shows current data without a manual refresh
    button — see the Insights and Weather-badge bullets above for both; v21 added
    `rashiShort()` to drop the "(English)" translation from Rashi names wherever displayed
    — "right now" panel, History rows, log toast — keeping only the short Sanskrit name,
    e.g. "Moon in Karka" instead of "Moon in Karka (Cancer)"; v22 added the collapsible
    House/Tithi pattern blocks + the "Patterns range" dropdown (see the dedicated bullet
    above) to keep Insights manageable long-term; v23 added a 🩸 "Period" activity option
    alongside Food; v24 removed 🍽️ Food and kept only 🩸 Period in its place (1-for-1
    swap, not a 6th button — Food logging wasn't being used) for period-cycle tracking (an
    activity, not a mood, so it's
    excluded from mood-sentiment Insights the same way Walk/Exercise/etc. are, but still
    shows in History with Moon/Tithi info and is included in the Tithi/house pattern
    groupings since those key off house/tithi fields rather than `isMoodEntry()`); v25
    added a "Your Gender" dropdown (Female/Male) in Settings under the Birth Chart section
    (`selGender`, persisted via `GENDER_KEY`/`loadGender()`/`saveGender()`, default
    `'female'`) so the 🩸 Period button is hidden entirely (`applyGenderVisibility()`,
    `display:none`) unless gender is set to Female; v26 swapped the 😴 Sleep activity
    button for 🤤 Hungry (same row position/slot, `data-mood="hungry"`), tracked
    identically to the other activities (excluded from mood-sentiment Insights, included
    in house/Tithi pattern groupings); v27 renamed the section title from "Log an
    activity" to "Daily check-ins" (HTML/CSS only, no behavior change) since Hungry/Period
    aren't really "activities"; v28 added 🦥 Lazy to the "More" moods (negative sentiment).
    **Bump this version string every
    time `Mindful-Moon-Tracker.html` changes** so installed PWAs/visited tabs pick up
    updates — see TimeZync's notes for why a plain refresh isn't enough.
  - **Important**: service worker registration (and the Chrome install/"Add to Home
    Screen" prompt) only works over `http(s)://`/`localhost`, not `file://`. Not yet
    deployed anywhere public (no GitHub Pages/QR code set up yet) — this is local-only for
    now until the user decides on a hosting target.

## Maintenance

- When adding a new file to this `other\mindfulness\` folder, add a short bullet here
  describing its purpose — do not add it to the root `.github/copilot-instructions.md`.
- Any change to the Moon-position engine must be re-validated against the `mhah-panchang`
  npm package for multiple dates before being trusted (see engine notes above).
- If/when a desktop `.hta` twin or GitHub Pages deployment is added, mirror the structure
  TimeZync uses (dual HTA+HTML kept in sync, deployment/QR-code notes) and update this file
  accordingly.

- **Location (v59, app 2.14.0):** DEFAULT_LOCATION is Toronto, Ontario, Canada. The Settings location input shows live Open-Meteo suggestions (geocodePlaces + #locList); the saved location comes from the tapped suggestion or the best match. Open-Meteo geocoding matches the city name only, so never send a full comma string to it (that was the old Toronto bug). Weather cache is keyed by lat,lon.

- **Backup exception (user request, 2026-11-19):** do NOT sync or push this folder (other\mindfulness) to the AutoBat-Backup repo any more. Everything else in AUTO BAT and the %USERPROFILE% scripts is still backed up as usual. Earlier copies already in the backup repo were left untouched.

- **Self-update (v2.15.0, cache v63).** service-worker.js is network-first (cache: 'no-cache', offline fallback to cache). The page calls eg.update() on load and when the app becomes visible, and reloads once on controllerchange, so a newer upload shows immediately. Still bump CACHE_NAME on every release so the browser sees a changed service worker.

- **Rahu/Ketu node option (v2.16.0, cache v69).** Transit tab has a Mean/True node selector (#selNode, key mindfulMoonNodeMode.v1, in SAFE_KEYS, default mean = Drik Panchang default). True node = osculating node from the Moon's position+velocity (	rTrueNode), nutation removed, Lahiri subtracted; matches Swiss Ephemeris at J2000 (123.95°) and stays within ~1.85° of mean. Retro flag is computed numerically for true node; mean is always retrograde.
