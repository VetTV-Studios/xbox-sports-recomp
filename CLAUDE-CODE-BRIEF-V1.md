# Muse Brief — xbox-sports-recomp: VetTV-Studios Fork to v1.0

## Context — read this first, do not skip

Upstream: https://github.com/Oantar/xbox-sports-recomp
Fork target: VetTV-Studios/xbox-sports-recomp (GPL-3.0 — keep the license, keep attribution, all distributed builds stay GPL-3.0)

This is a **Football Launcher for static recompilations of NCAA Football 12 and Madden NFL 12 (Xbox 360)** for Windows, Linux, and Steam Deck. Unofficial fan project. **BYO discs/ISOs only — no game files are included, none may be added, committed, or distributed. Ever.**

### Critical structural fact about upstream
The upstream GitHub repo contains **only `README.md` and `LICENSE`** (2 commits). The actual source is **not in git** — it ships as `FootballLauncher-<version>-Source.zip` inside each GitHub Release. Latest release at fork time: **v0.7.5 (2026-12-13)**.

So step 1 is importing that source into the fork. Without it, there is nothing to build.

Upstream's stated state (v0.7.5 README): both games start, play whole games, and save. This is an early version. Our job is **not** to re-recomp the games from scratch. Our job is to turn the 0.7.x launcher into a clean, reproducible, tested **v1.0**.

## Phase 1 — Import and prove the build (do this, nothing else first)

1. Download the v0.7.5 release Source zip from upstream Releases. Unzip it into the root of this fork repo, replacing/expanding the placeholder README-only tree. Preserve upstream LICENSE and attribution.
2. Commit that as a single, clearly-labeled import commit: `Import upstream v0.7.5 source from release zip (repo contained README+LICENSE only)`
3. Inventory what you imported: languages, build system, entry points, installer scripts (Windows Setup .exe builder, Linux/SteamOS .sh builder), update mechanism, and bug-report flow. Write it to `docs/IMPORT-NOTES.md` — what exists, what builds it, what is missing/undocumented.
4. Build it from source on Windows 10/11, following whatever the source itself documents. Fix *build-blocking* issues only in this phase. No features, no rebranding yet.
5. Report back: does a clean clone + documented steps produce the Windows installer? Yes/no, with the exact failure log if no.

**Stop and report after Phase 1.** Do not proceed to Phase 2 on your own.

## Phase 2 — v1.0 hardening (only after Phase 1 is verified)

Goal definition for v1.0 — all of these, nothing beyond them:
- Reproducible build from the fork repo (a fresh clone builds; no "source zip" step for our own releases)
- Windows installer builds, installs, launches; Linux/Steam Deck setup script still present and unbroken
- ISO flow verified: launcher finds ISOs in `ISOs GO HERE`, recognises NCAA Football 12 (USA) and Madden NFL 12 (World) by content regardless of filename, builds each game once (~2–10 min), then Play works
- Requirements check surfaced clearly in the launcher: 64-bit, DirectX 12 GPU, AVX CPU, original discs only, no title update, ~6.5 GB per game + 2.5 GB build headroom
- Save persistence and a full-game playthrough verified for **both** titles (using the owner's own ISOs — never commit, upload, or log game files)
- Bug-report button still works and still collects only the anonymised system info described in v0.7.5 (system, model, CPU, RAM, GPU/driver, screen — no names, no serials)
- Self-update does **not** silently pull upstream binaries over fork builds — audit it, and either point it at this fork's releases or disable it with a clear note. Flag which you did and why.
- Version bumped to 1.0.0, release notes drafted (not published)

Explicitly out of scope for v1.0:
- No new games/titles, no title-update support, no other disc regions
- No game-file distribution, no ISO downloading, no bypass of any disc/ownership check
- No rebrand that removes upstream attribution or implies EA / NFL / NCAA / Microsoft endorsement
- No online/multiplayer features

## Rules
- GPL-3.0 compliance throughout. Keep LICENSE untouched.
- Names "NCAA Football 12" / "Madden NFL 12" are used only to say which games this is for.
- Ask before: publishing a release, changing the update endpoint, or deleting any upstream file.
- Effort/model: muse-wonder-full-1.0, effort **xhigh**.
