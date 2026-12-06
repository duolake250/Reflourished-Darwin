# Chinese Localization for PvZ2 Reflourished (Darwin Port)

This fork tracks upstream `oenderg/Reflourished-Darwin` unchanged. It exists to
host builds for a fan-made Chinese localization of **Plants vs. Zombies 2:
Reflourished** (mod version 1.5.0, port version Darwin 1.5.7) running on macOS
via the Darwin port. This document is the complete technical state of the
localization, written so that any engineer or AI agent can pick up the work
without prior context.

## Status summary

| Component | State |
|---|---|
| String translation (30,138 keys) | Complete: Traditional Chinese, Simplified Chinese, and Simplified+English bilingual packs |
| UI font CJK coverage (shipping) | FB font + 350 appended glyphs ≈ 98.5% of translated character occurrences; rarest 831 chars render as dashes |
| Full-coverage fonts | Built and verified offline (see "OBB enlargement"); awaiting on-device test |
| Dialogue font CJK | Stock font has zero CJK (dialogue renders as boxes); fixed by the full-coverage fonts, pending the same test |
| Loading-screen CJK | Impossible: that screen uses a framework-embedded font with no CJK; loading tips ship English-only |

## 1. Strings

- Source table: `LawnStrings-en-us.rton`, 30,144 key occurrences / 30,138
  unique keys. The RTON codec round-trips the unmodified file byte-identically.
- Builds must be **occurrence-accurate**: the decoded key/value list is a dict
  view (last occurrence wins) and at least one shared define (`SUNCARRIER50`)
  was corrupted by dict-based building. Verify at occurrence level, never
  dict level.
- Pack rules (learned from in-game failures):
  - Values containing substitution tokens (`{DAYS_LEFT}`, `{COUNT}`, …;
    1,492 values) must stay **single-line native-only**. Appending a second
    language line breaks the game's placeholder substitution (raw tokens
    render on screen).
  - `LOADING` + `LOADINGTEXT_*` (169 keys) ship **English-only**: the loading
    screen renders with a framework font embedded in the game binary that
    contains no CJK glyphs and is not part of the modifiable font group.
  - `{SAY:…}` markup tags are markup, not substitution tokens; they are
    preserved as-is.
- Delivery: the strings ship inside `1.5.0.main.tar`, which the port stages
  into `~/Library/Application Support/PvZ2 Reflourished/No_Backup/`.
- Offline pinning: set `TL_PVZ2_CDN=offline` (e.g. `launchctl setenv
  TL_PVZ2_CDN offline`) to force the port to serve the local cache tar on
  every launch. Without it, a successful online fetch atomically replaces
  the cache tar with the stock English one. The flag is per-login-session.

## 2. Fonts — the shipping approach (in-place OBB patch)

- Game fonts live in RSB group 483 (`LoadingFonts`) inside the OBB
  (`main.675.com.ea.game.pvz2_rfl.obb`, stock size 1,435,484,160 bytes).
  Group offset 198,594,560, total size 2,445,312 (4,096 header page + zstd
  stream; stream hard cap 2,441,216; decompressed part cap 4,943,872).
- The group holds 13 fonts. Relevant ones: `FBUSV8C5EI` (internal family
  `fbUsv8C5eI`, 4,080,432 bytes, the UI font; the loader identifies fonts by
  **internal family name**) and `BRIANNETOD` (59,948 bytes, the dialogue
  font, zero CJK stock; its missing-glyph is a box, FB's is a dash).
- Empirically proven safe edits: appending glyphs, adding cmap entries,
  stripping hinting (drop `fpgm`/`prep`/`cvt `, `kern`, (0,3) cmap;
  post table → format 3.0).
- Empirically proven crashers: foreign font bodies, subset-rebuilt FB,
  emptied glyphs, and **outline swaps in original slots**. Slot recycling is
  closed. Crash forensics: the game installs its own crash handler
  (signal 11 logged to `pvz2.log`, no macOS `.ips`); failures land at a fixed
  offset in the resource-loading object graph (`libPVZ2.so` vaddr
  0x1658a44), dereferencing a wild pointer — it is not a font parser and not
  a checksum/validation branch.
- Shipping font ("v20"): FB + GenSen Rounded 2 B grafts for the 350 most
  frequent missing Traditional chars + hint-stripped small fonts. Stream
  2,435,834 (margin 5,382). Installed by a single `dd` write of the
  2,445,312-byte group region; the OBB file size never changes.

## 3. Full-coverage fonts + OBB enlargement (the current frontier)

Principle set by the project owner: **purely additive** — original fonts and
original English are never modified or removed; CJK glyphs are only appended.

- Union charset of the full translation (Traditional ∪ Simplified):
  4,308 CJK characters.
- FB needs only 1,177 appended glyphs (its stock cmap is GB-flavoured and
  already covers most Simplified chars) → 4,613,436 bytes.
- BRIANNETOD needs all 4,308 → 1,874,620 bytes.
- Resulting group stream: 3,787,491 bytes — 1,346,275 over the stock cap, so
  the group must grow. Method: rebuild the OBB with the group enlarged and
  rewrite the RSB v4 group-info table (3,560 groups; record size 204;
  table at file offset 2,837,344): group 483 gets size 3,791,587,
  p0_zsize 3,787,491, p0_size 7,290,852; the 3,076 following groups shift
  their offsets by +1,346,275. No header field stores the total file size.
  Re-parsing the patched table verifies full contiguity; new OBB size
  1,436,830,435. The one-click rebuild script keeps the previous OBB as
  `.pre-enlarge.bak`; a pristine stock backup allows full rollback.
- Open questions: (a) does the enlarged OBB boot on device (test pending);
  (b) does the slim shell accept a pre-existing data folder/OBB, or does it
  re-download and/or verify size/hash on first launch (if it verifies, the
  check lives in the shell — this fork is where it would be patched).

## 4. Builds from this fork

- GitHub Actions workflow `Build` (build.yml), manual dispatch.
- Working inputs: `platforms = Mac`, `variants = Slim`, `publish = off`,
  `obb_url` empty (the mod's own OBB link is used), and **`apk_url` must be
  set explicitly** to the official APK file link. Leaving `apk_url` empty
  fails in under a minute on any fork: the fallback "build-inputs" draft
  release exists only in the upstream repository; forks do not inherit
  releases.
- A stock build from this fork has been produced and verified
  (DMG ≈ 60.8 MB, slim = shell + converted game code; the 1.4 GB OBB is
  fetched on first launch).

## 5. Hard-won invariants

- Never change the OBB's size with in-place `dd` installs (the enlargement
  above is a full rebuild with a rewritten table, not a patch).
- Installs ship as one self-verifying script plus its data blob; expected
  hashes/pairs are generated from the artifact, never hand-typed.
- Never write to the OBB while the game is running.
- String packs are verified occurrence-by-occurrence against the source
  table before packaging (52 tar members; all non-`en-us` members must stay
  byte-identical to stock).

## 6. Terminology (world names, zh-TW)

Reflourished 返茂 · Ancient Egypt 古埃及 · Pirate Seas 海盜港灣 · Wild West
狂野西部 · Frostbite Caves 冰河時代 · Lost City 失落之城 · Far Future 未來世界 ·
Dark Ages 黑暗時代 · Big Wave Beach 巨浪沙灘 · Neon Mixtape Tour 搖滾年代 ·
Jurassic Marsh 侏羅紀沼澤 · Modern Day 現代世界 · Steam Ages 蒸汽時代 ·
Sky City 天空之城 · Fairytale Forest 童話森林 · Roman Garden 羅馬花園 ·
Feastivus Fisticuffs 節日大亂鬥 · Sinister Carnival 幽暗嘉年華 · Hollows Eve
極寒幽谷 · Lunar Zoo Year 農曆獸年 · Penny 潘妮.

---

Fan work, not affiliated with EA, PopCap, or the Reflourished team. Game
assets remain the property of their respective owners.
